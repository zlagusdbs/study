# Kafka
- Kafka Cluster
  - Broker
  - Topic
  - Partition
    - Partition 갯수
  - Group Coordinator
- Producer
  - Partition Assignment Strategy
  - Send(with acks)
  - Idempotent Producer
- Consumer
  - Consumer의 구성요소
- Consumer Group
  - Partition과 Consumer의 갯수
    - 실무 팁
  - Rebalance
    - Rebalance 주의사항
  - Partition Assignment Strategy
  - Consumer 배포 전략(Recreate, RollingUpdate)
- Zookeeper
  - KRaft
- Trouble Shooting
- Logging
  - Segment
  - Retention
  - Log Compaction
- Kafka Design
  - Delivery Semantics
  - Message 설계
  - Retry & DLT(Dead Letter Topic)
  - Transactional Outbox Pattern
  - Enterprise Integration Patterns
    - Request-Reply Pattern
- Spring for Apache Kafka
- Reference

---

# Kafka Cluster
- Broker들의 집합(보통 Broker는 3개 이상으로 구성한다. 홀수개를 추천하는 것은 과반수로 Leader를 선출하는 Zookeeper 또는 KRaft Controller이다)
- Message 순서보장은 하나의 파티션 내에서만 가능하다.
![Kafka Cluster Architecture](../Resource/Architecture%2C%20Kafka/%EC%8A%AC%EB%9D%BC%EC%9D%B4%EB%93%9C1.PNG)

![Producer](../Resource/Architecture%2C%20Kafka/%EC%8A%AC%EB%9D%BC%EC%9D%B4%EB%93%9C2.PNG)
- [Producer](Kafka.md#producer)

![Consumer](../Resource/Architecture%2C%20Kafka/%EC%8A%AC%EB%9D%BC%EC%9D%B4%EB%93%9C3.PNG)
- [Consumer](Kafka.md#consumer)

## Broker
Producer와 Consumer간의 Message는 Serialized된 Message(byte array 형태)만 전송이 가능하기 때문에, serialized된 Message(byte array)만 저장된다.

## Topic
K8S의 Namespace와 같은 의미이다. 즉, 논리적 묶음을 뜻한다.

## Partition
Message가 실제로 저장되는 단위이다. 서버의 역할은 Partition이 아닌 Broker가 한다.
K8S의 Pod이 여러 Node에 나뉘어 뜨는 것처럼, Partition은 여러 Broker에 나뉘어 저장된다. 단, 동일한 Pod들과 달리 Partition은 서로 다른 Message를 저장한다.

- Kafka는 하나의 파티션 내에서만 메시지 순서를 보장한다.
- Leader Partition, Follower Partition을 두어 HA를 구성함에 있어, Message의 누락을 방지한다.
  - Leader Partition: Producer의 쓰기와 Consumer의 읽기를 처리하는 Partition
  - Follower Partition: Leader Partition과 다른 Broker에서 Leader Partition을 복제한다.
  - replication-factor: Leader Partition을 포함한 전체 복제본의 갯수. Broker 갯수보다 클 수 없다.

### Replicas
Partition의 복제본을 가지고 있는 Broker 목록. Leader Partition의 Broker도 포함한다.

### ISR(In-Sync Replicas)
Replicas 중 Leader Partition의 최신 Message까지 복제된 목록. Leader Partition의 Broker도 포함한다.

### Preferred Leader Election
Broker가 shutdown되면 다른 Broker가 Leader Partition을 맡는다. 재기동 된 후, 파티션 별로 최초에 지정된 Leader(Replicas 목록의 첫번째 Broker)로 되돌린다.

- Follower Partition들은 누구라도 Leader Partition이 될 수 있지만, 단, ISR 내에 있는 Follower Partition들만 가능하다.
- Leader Partition은 Follower Partition들이 최신 Message까지 복제했는지 지속적인 모니터링을 하며, 뒤처지면 ISR에서 제외한다([replica.lag.time.max.ms](Kafka.md#option)).

### Unclean Leader Election
Leader Partition이 shutdown되고, Follower Partition이 Leader Partition으로 승격되어야 할 때, Offset 정보가 완전히 복제된 상태가 아니라면, 묻고 떠블로 갈지를 정하는 설정이다.

- 허용하면 서비스는 계속되지만, 복제되지 않은 Message는 유실된다.
- 허용하지 않으면(기본) ISR에 있던 Broker가 다시 살아날 때까지, 해당 Partition을 사용할 수 없다.

### Partition 갯수
Partition 갯수는 Broker 갯수와 무관하며, Topic 별로 정한다.

- 산정방법: 하나의 [Consumer-Group](Kafka.md#consumer-group)에서 동시에 처리할 Consumer 갯수를 기준으로 한다.
  - ex. 초당 1,000건이 들어오고 Consumer 하나가 초당 300건을 처리한다면, Consumer는 4개가 필요하고 Partition은 4개 이상이어야 한다.
  - 2, 3, 6개의 Consumer에 고르게 나뉘도록, 나누어떨어지는 수(ex. 6)를 주로 사용한다.
- Partition은 늘릴 수만 있고, 줄일 수 없다.
  - Partition 마다 offset이 따로 매겨지기 때문에, 합치면 offset과 Consumer가 커밋한 위치가 맞지 않는다.
- Partition을 늘리면 같은 key의 Message가 다른 Partition으로 갈 수 있다.
  - key의 Partition은 hash(key) % Partition 갯수로 정해지며, 이미 저장된 Message는 옮겨지지 않는다.
  - 늘리는 시점에는 같은 key의 순서가 섞일 수 있다.
- Partition을 꼭 줄여야 한다면, Partition이 적은 새로운 Topic을 만들어 옮긴다.
  ```text
  # 방법 1. 새로운 Topic으로 전환(무중단)
  새 Topic 생성 -> Consumer가 옛 Topic과 새 Topic을 모두 구독 -> Producer를 새 Topic으로 전환 -> 옛 Topic의 lag이 0이 되면 구독 해제 후 삭제

  # 방법 2. 같은 이름으로 재생성(중단)
  Producer 중지 -> 남은 Message 처리 -> Topic 삭제 -> 적은 Partition으로 재생성 -> Producer 시작
  ```

## Group Coordinator
- Kafka Broker 중 하나가 Consumer Group에 대한 Group Coordinator 역할을 맡는다.
- internal topic(내부적으로 생성되는 토픽)으로 __consumer_offsets 토픽을 갖는다.
- Consumer의 [ConsumerCoordinator](Kafka.md#consumer)가 보낸 OffsetCommitRequest에 대해 offset을 저장한다.
  - __consumer_offsets key: consumer group name, topic name, partition 번호(ex. consumer-group-01, sample-topic, 0)
  - __consumer_offsets value: 마지막 커밋된 offset 정보
  - Consumer가 아닌 Consumer Group 단위로 저장하기 때문에, 담당 Consumer가 바뀌어도 이어서 처리할 수 있다.

## Option
replica.lag.time.max.ms
- Follower Partition이 지정된 시간내에 Leader Partition의 최신 Message까지 가져가지 못하면, ISR에서 제외한다. 기본은 30초

min.insync.replicas
- Topic, Broker의 설정 값으로 Producer가 acks=all로 성공적으로 메시지를 보낼 수 있는 최소한의 ISR 갯수를 의미한다. Leader Partition도 갯수에 포함하며, 기본은 1이다.
- 즉, replication-factor=3, min.insync.replicas=2이면, Broker 1개가 shutdown되어도 쓰기가 가능하다. 2개가 shutdown되면 NotEnoughReplicasException이 발생한다.

auto.leader.rebalance.enable
leader.imbalance.check.interval.seconds
- Preferred Leader Election 수행 여부 및 수행주기. 기본은 true, 300초

unclean.leader.election.enable
- Unclean Leader Election 수행 여부. 기본은 false


## Command
특정 Topic 조회
```console
[root@kafka-user ~]# kafka-topics --bootstrap-server localhost:9092 --list --topic topic-sample
--------------------------------------
- Command
  - 특정 topic(topic-sample)을 조회한다.
```

특정 Topic 상세조회
```console
[root@kafka-user ~]# kafka-topics --bootstrap-server localhost:9092 --describe --topic topic-sample
--------------------------------------
- Command
  - 특정 topic(topic-sample)을 상세조회한다.
```

Topic 생성
```console
[root@kafka-user ~]# kafka-topics --bootstrap-server localhost:9092 --create --topic topic-sample
--------------------------------------
- Command
  - 특정 topic(topic-sample)을 생성한다.
```

Topic/Multi Partition 생성
```console
[root@kafka-user ~]# kafka-topics --bootstrap-server localhost:9092 --create --topic topic-sample --partitions 3
--------------------------------------
- Command
  - 특정 topic(topic-sample)을 생성한다.
- Option
  - --partitions
    - multi partition을 만들며, 값으로는 갯수를 기재한다.
```

Topic의 Partition 추가
```console
[root@kafka-user ~]# kafka-topics --bootstrap-server localhost:9092 --alter --topic topic-sample --partitions 6
--------------------------------------
- Command
  - 특정 topic(topic-sample)의 partition을 6개로 늘린다.
- Option
  - --partitions
    - 추가할 갯수가 아니라, 늘린 뒤의 전체 갯수를 기재한다. 현재보다 작은 값은 사용할 수 없다.
```

# Producer
## 파티션 할당 전략(Partition Assignment Strategy)
- Key값을 가지는 Message 전송의 파티션 분배 전략
  - hash(key) % Partition 갯수로 정한다. 즉, 같은 key는 항상 같은 Partition으로 전송된다.
  - 순서가 지켜져야 하는 단위를 key로 정한다.
    ```text
    # key: 주문번호
    주문 100 생성(key=100) -> Partition 0
    주문 100 취소(key=100) -> Partition 0  // 같은 Partition이므로 순서 보장
    주문 200 생성(key=200) -> Partition 1  // 주문 100과의 순서는 보장되지 않는다
    ```
  - 특정 key에 Message가 몰리면, 하나의 Partition에만 쌓인다(Hot Partition).
- Key값을 가지지 않는 Message 전송의 파티션 분배 전략
  - Round Robin
    - Kafka 2.4 버전 이전 기본 파티션 분배 전략
    - Producer는 데이터를 보내기 전, Batch(=Buffer)에 데이터를 저장하는데, 데이터를 빨리 채우지 못하면 전송이 늦어지거나 배치를 다 채우지 못하고 전송 하면서 성능이 떨어질 수 있다.
  - Sticky(끈끈한)
    - Kafka 2.4 버전 이후 기본 파티션 분배 전략
    - 같은 파티션에 메시지를 묶어서 보내는 방식을 말하며, Record Accumulator의 Batch 가 이에 해당된다.

## Send(with acks)
Producer는 Leader Partition을 가진 Broker에게만 메시지를 보낸다.

- acks
  - acks 0
    - Producer는 Broker로 부터 수신 확인을 받지 않고, 다음 Message를 전송한다.
    - 단, Send의 누락여부를 알 수 없다.
  - acks 1
    - Producer는 Broker로 부터 수신 확인을 받으나, Follower Partition에 복제되었는지는 확인하지 않는다.
    - 단, 복제되기 전에 Leader Partition의 Broker가 shutdown되면 Message는 유실될 수 있다.
  - acks all(또는 acks -1)
    - Producer는 ISR 전체에 복제되었다는 확인을 받는다. Kafka 3.0 부터 기본값이다.
    - min.insync.replicas와 함께 설정한다. ISR에 Leader Partition만 남으면, acks 1과 같아지기 때문이다.

## Idempotent Producer
Producer가 재시도 하더라도 Message가 중복 저장되지 않고, 순서가 유지되도록 한다.

- enable.idempotence=true이며, Kafka 3.0 부터 기본값이다.
- 조건
  - acks=all
  - retries > 0
  - max.in.flight.requests.per.connection <= 5
- Producer의 재시도로 인한 중복만 막는다. Application이 같은 Message를 두 번 send() 하는 것은 막지 못한다.

## Option
retries, delivery.timeout.ms
- 전송에 실패하면 재시도한다. retries의 기본값은 2147483647이며, 실제로는 delivery.timeout.ms(기본 2분)가 지나면 실패로 처리한다.

linger.ms
- Batch를 채우기 위해 기다리는 시간. Kafka 4.0 부터 기본값은 5이며, 이전 버전은 0이다.

batch.size
- Partition 별로 묶어서 보내는 Batch의 최대 bytes. 기본은 16384(16KB)

max.block.ms
- send() 호출 시 metadata를 가져오거나 buffer 공간을 기다리는 최대 시간. 기본은 1분
- Broker에 연결할 수 없으면 send()를 호출한 Thread가 이 시간만큼 멈출 수 있기 때문에, 요청을 처리하는 Thread에서 호출한다면 짧게 설정한다.

max.in.flight.requests.per.connection
- 응답을 받지 않은 상태로 동시에 보낼 수 있는 요청의 갯수. 기본은 5
- enable.idempotence=false이고 값이 2 이상이면, 재시도로 인해 순서가 바뀔 수 있다.

## Command
producer cli
```console
[root@kafka-user ~]# kafka-console-producer --bootstrap-server localhost:9092 --topic topic-sample
> 보낼메시지1
> 보낼메시지2
> 보낼메시지3
--------------------------------------
- Command
  - topic에 데이터를 보낸다.
```

```console
[root@kafka-user ~]# kafka-console-producer --bootstrap-server localhost:9092 --topic topic-sample --property key.separator=: --property parse.key=true
> user1:보낼메시지1
> user2:보낼메시지2
> user3:보낼메시지3
--------------------------------------
- Command
  - topic에 데이터를 key/value 형태로 보낸다.
```

## Java Producer Client API
KafkaProducer의 구현(Sync, Async)
```java
public class SimpleProducer {
  public static void main(String[] args) {
    // Server 정보
    String kafkaIp = "localhost:9092";
    String topicName = "simple-topic";
      
    // Properties
    Properties props = new Properties();
    props.setProperty(ProducerConfig.BOOTSTRAP_SERVERS_CONFIG, kafkaIp);
    props.setProperty(ProducerConfig.KEY_SERIALIZER_CLASS_CONFIG, StringSerializer.class.getName());
    props.setProperty(ProducerConfig.VALUE_SERIALIZER_CLASS_CONFIG, StringSerializer.class.getName());
    
    // KafkaProducer
    KafkaProducer<String, String> kafkaProducer = new KafkaProducer<String, String>(props);
    
    // ProducerRecord
    ProducerRecord<String, String> producerRecord = new ProducerRecord<>(topicName, "key", "value");
    
    // KafkaProducer message send
    try {
      // Sync
      Future<RecordMetadata> future = kafkaProducer.send(producerRecord);
      RecordMetadata syncRecordMetadata = future.get();

      // ASync
      kafkaProducer.send(producerRecord, new Callback(){
        @Override
        public void onCompletion(RecordMetadata recordMetadata, Exception exception){
          // TODO
        }
      });
    } catch (Exception e) {
    } finally {
      kafkaProducer.flush();
      kafkaProducer.close();
    }
  }
}
```

# Consumer
- Consumer의 구성요소
  - Fetcher
    - Linked Queue에 데이터가 있다면, 데이터를 반환하고, 없다면 ConsumerNetworkClient에게 데이터를 요청한다.
    - Fetcher는 Linked Queue에서만 데이터를 가져온다는 점을 인지해야 한다.
  - Linked Queue
  - ConsumerNetworkClient
    - Broker에게 데이터를 요청하며, Broker에 데이터가 없을 시, poll(Duration)에 설정한 시간까지 기다린다.
    - 단, 기다리는 중이라도 데이터가 들어오면 바로 반환한다.
  - SubscriptionState: 구독중인 Topic, 할당받은 Partition, 읽을 offset의 상태를 관리한다.
  - ConsumerCoordinator
    - Group Coordinator와 통신하며, Consumer Group 참여와 offset commit을 담당한다.
      ```text
      Consumer                                   Broker A     Broker B (Group Coordinator)
         |                                          |                    |
         | -- FindCoordinatorRequest -------------> |                    |
         | <- FindCoordinatorResponse (Broker B) -- |                    |
         |                                                               |
         | -- JoinGroupRequest ----------------------------------------> |
         | <- JoinGroupResponse (leader, members) ---------------------- |
         |                                                               |
         | -- SyncGroupRequest ----------------------------------------> |
         | <- SyncGroupResponse (assigned partitions) ------------------ |
         |                                                               |
         | -- HeartbeatRequest ----------------------------------------> |
         | -- OffsetCommitRequest -------------------------------------> |
      ```
      - FindCoordinator: 아무 Broker(Broker A)에게 Group Coordinator가 누구인지 물어본다. 이후에는 Group Coordinator(Broker B)와 통신한다.
      - JoinGroup: 모든 Consumer가 Consumer Group에 참여를 요청한다. Group Coordinator는 Consumer 중 하나를 Leader로 정하고, Leader에게만 전체 Consumer 목록을 보낸다.
      - SyncGroup: Leader Consumer는 Partition 할당 결과를 담아서, 나머지 Consumer는 빈 상태로 요청한다. 모든 Consumer는 자신에게 할당된 Partition을 응답받는다.
      - Heartbeat: 주기적으로 보낸다.
      - OffsetCommit: commit 시점에 보낸다.
    - Consumer의 Manual Commit의 Sync, Async
      - Sync
        ```text
        1차 poll() -> 처리.. -> 1차 poll()의 commit -> 실패 -> 1차 poll()의 commit 재시도 -> commit 성공 -> 2차 poll()
        ```
      - Async
        ```text
        1차 poll() -> 처리.. -> 1차 poll()의 commit 요청 -> (응답을 기다리지 않음) 2차 poll() -> 처리.. -> 2차 poll()의 commit 요청
                                      └-> 실패 -> 재시도하지 않고 callback으로 전달
        ```
        - 재시도하지 않는 이유: 늦게 재시도한 1차 commit이 2차 commit을 덮어쓰면, offset이 뒤로 돌아가기 때문이다.
        - 1차 commit이 실패해도 2차 commit이 성공하면, 1차의 offset도 포함된다.
        - 보통 평소에는 Async로 하고, 종료하기 전에는 Sync로 한다.
  - Heart Beat Thread: 별도의 쓰레드로 Broker에게 Heart Beat을 보내 건재함?!을 알린다.

- subscribe()를 사용하는 Consumer는 단 하나의 [Consumer-Group](Kafka.md#consumer-group)에 소속되어야 하며, Consumer-Group은 1개 이상의 Consumer를 가질 수 있다.

## Option
auto.offset.reset
- Consumer Group이 커밋한 offset이 없거나, 커밋한 offset의 Message가 이미 삭제되었을 때, 어디서부터 읽을지 설정하는 옵션. 커밋한 offset이 있으면 사용되지 않는다.
  - latest(기본): 접속한 이후에 들어오는 Message부터 읽는다. 이전에 쌓인 Message는 읽지 않는다.
  - earliest: 남아있는 Message 중 가장 오래된 것부터 읽는다.
  - none: Exception을 발생시킨다.

fetch.min.bytes
- Fetcher가 record들을 읽어들이는 최소 bytes. Broker는 fetch.min.bytes 이상의 새로운 메시지가 쌓이거나, fetch.max.wait.ms가 지날 때 까지 전송을 하지 않음. 기본은 1

fetch.max.wait.ms
- 데이터가 fetch.min.bytes 보다 적을 때, Broker가 응답하지 않고 기다리는 최대 시간. 기본은 500ms
- poll(Duration)은 Consumer가 데이터를 기다리는 최대 시간이고, 해당 옵션은 Broker가 기다리는 최대 시간이다.

max.partition.fetch.bytes
- Fetcher가 파티션별 한번에 최대로 가져올 수 있는 bytes. 기본은 1MB

max.poll.records
- poll() 한번에 가져오는 최대 record 갯수. 기본은 500
- 한 건의 처리시간이 길다면 줄여서, max.poll.interval.ms를 넘지 않도록 한다.

max.poll.interval.ms
- poll()과 다음 poll() 사이의 최대 간격. 기본은 5분
- 넘으면 처리중이더라도 장애로 판단하고 Rebalance가 이루어진다.

session.timeout.ms
- 해당 시간내에 Heartbeat이 없으면 Consumer가 죽은 것으로 판단한다. 기본은 45초

heartbeat.interval.ms
- Heartbeat을 보내는 주기. 기본은 3초이며, session.timeout.ms의 1/3 이하로 설정한다.

isolation.level
- Transaction으로 보낸 Message를 읽는 기준. 기본은 read_uncommitted이며, read_committed는 commit된 Message만 읽는다.

enable.auto.commit
- Data를 읽어 온 후, Broker에 바로 commit하지 않고, 정해진 주기(auto.commit.interval.ms, 기본 5초) 마다 자동으로 Commit을 수행한다. 기본은 true
- 처리를 다른 Thread에 맡기면, 처리가 끝나기 전에 commit되어 유실될 수 있다.

## Command
Record 조회
```console
[root@kafka-user ~]# kafka-console-consumer --bootstrap-server localhost:9092 --topic topic-sample --from-beginning
--------------------------------------
- Command
  - Consumer로 데이터를 읽어들인다.
- Option
  - --from-beginning
    - 커밋한 offset이 없을 때, 남아있는 Message 중 가장 오래된 것부터 읽는다(auto.offset.reset=earliest).
```

Record 조회(key/value 형태)
```console
[root@kafka-user ~]# kafka-console-consumer --bootstrap-server localhost:9092 --topic topic-sample --property print.key=true --property print.value=true --from-beginning --property print.partition=true
--------------------------------------
- Command
  - Consumer로 데이터를 key/value형태로 읽어들인다.
- Option
  - --from-beginning
    - 커밋한 offset이 없을 때, 남아있는 Message 중 가장 오래된 것부터 읽는다(auto.offset.reset=earliest).
  - --property print.key=true
    - console에 key의 노출유무를 기재
  - --property print.value=true
    - console에 value의 노출유무를 기재
  - --property print.partition=true
    - console에 partition정보 노출유무를 기재
```

## Java Consumer Client API
KafkaConsumer의 구현
```java
public class SimpleConsumer {
  public static void main(String[] args) {
    // Server 정보
    String kafkaIp = "localhost:9092";
    String topicName = "simple-topic";
    String groupId = "group-id-01";

    // Properties
    Properties props = new Properties();
    props.setProperty(ConsumerConfig.BOOTSTRAP_SERVERS_CONFIG, kafkaIp);
    props.setProperty(ConsumerConfig.KEY_DESERIALIZER_CLASS_CONFIG, StringDeserializer.class.getName());
    props.setProperty(ConsumerConfig.VALUE_DESERIALIZER_CLASS_CONFIG, StringDeserializer.class.getName());
    props.setProperty(ConsumerConfig.GROUP_ID_CONFIG, groupId);

    // Manual Commit을 사용한다. true(기본)이면 commitSync(), commitAsync()를 호출하지 않아도 된다.
    props.setProperty(ConsumerConfig.ENABLE_AUTO_COMMIT_CONFIG, "false");

    // KafkaConsumer
    KafkaConsumer<String, String> kafkaConsumer = new KafkaConsumer<String, String>(props);
    kafkaConsumer.subscribe(List.of(topicName));  // 단일, 복수 topic 모두 Collection으로 전달한다

    // 종료 요청이 오면, 별도의 Thread로 KafkaConsumer의 wakeup을 호출. poll()을 시작하기 전에 등록해야 한다.
    Thread mainThread = Thread.currentThread();
    Runtime.getRuntime().addShutdownHook(new Thread() {
      public void run() {
        kafkaConsumer.wakeup();  // 대기중인 poll()에서 WakeupException을 발생시킨다.
        try {
          mainThread.join();     // mainThread가 close()까지 완료하기를 기다린다.
        } catch (InterruptedException e) {
          Thread.currentThread().interrupt();
        }
      }
    });

    // ConsumerRecords
    try {
      while (true) {
        ConsumerRecords<String, String> consumerRecords = kafkaConsumer.poll(Duration.ofMillis(1000));  // 데이터가 없으면 최대 1초 기다린다. 데이터가 있으면 바로 반환한다.
        for (ConsumerRecord<String, String> consumerRecord : consumerRecords) {
          // TODO
        }

        // poll()로 가져온 전체의 offset을 commit하기 때문에, 모두 처리한 뒤(for문 밖)에 호출한다.
        kafkaConsumer.commitAsync(new OffsetCommitCallback(){
          @Override
          public void onComplete(Map<TopicPartition, OffsetAndMetadata> offsets, Exception exception) {
            if(exception != null) {
              // TODO: error processing
            }
          }
        });
      }
    } catch (WakeupException we) {
      // poll()에서 발생하므로, 이전에 가져온 record는 모두 처리된 상태이다. 종료하기 전에는 Sync로 commit한다.
      try {
        kafkaConsumer.commitSync();
      } catch (CommitFailedException cfe) {
        // TODO: 이미 Rebalance되어 commit할 수 없다.
      }
    } finally {
      // 처리중에 다른 Exception이 발생하면, commit하지 않고 종료하여 다시 처리되도록 한다.
      kafkaConsumer.close();
    }
  }
}
```

# Consumer Group
- Consumer Group 내 Consumer의 변화가 있을 때 마다 Rebalancing이 이루어진다.
- Partition의 할당은 Consumer Group 별로 이루어진다.(다른 [Consumer-Group](Kafka.md#consumer-group)과는 신경쓰지 않는다)

## Partition과 Consumer의 갯수
- 하나의 Partition은 같은 Consumer Group 내에서 하나의 Consumer에게만 할당된다.
- 하나의 Consumer는 여러개의 Partition을 할당받을 수 있다.
- 하나의 Consumer Group은 여러개의 Topic을 구독할 수 있다.

갯수에 따른 동작
- Partition > Consumer: 하나의 Consumer가 여러개의 Partition을 처리한다. Consumer를 늘리면 처리량이 늘어난다.
- Partition = Consumer: 1:1로 할당된다. 해당 Partition 갯수에서 처리량이 최대이다.
- Partition < Consumer: 남는 Consumer는 할당받지 못하고 대기한다. 처리량은 늘지 않으며, 다른 Consumer가 죽었을 때 이어받는다.

```text
# Topic: 1개, Partition: 6
Consumer 1개: 6
Consumer 2개: 3, 3
Consumer 4개: 2, 2, 1, 1
Consumer 6개: 1, 1, 1, 1, 1, 1        // 1:1
Consumer 8개: 1, 1, 1, 1, 1, 1, 0, 0  // 2개는 대기
```

### 실무 팁
- 가장 바쁠 때를 기준으로 1:1이 되도록 Partition 갯수를 정하고, 평소에는 Consumer를 그보다 적게 운영한다.
  - ex. 평소 Consumer 2개, 최대 6개가 필요하다면 Partition은 6개로 한다.
- Consumer의 갯수는 Pod 갯수가 아니라, KafkaConsumer Instance의 갯수이다.
  - Consumer 갯수 = Pod 갯수 * concurrency
  - ex. Pod 3개, concurrency 2이면 Consumer는 6개이므로, Partition 6개와 1:1이 된다.
- Consumer 갯수는 Partition 갯수의 약수로 한다. 나누어떨어지지 않으면, 일부 Consumer에게 더 많이 할당된다.
- Auto Scaling(HPA)을 사용한다면, 최대 Pod 갯수 * concurrency가 Partition 갯수를 넘지 않도록 한다. 넘는 만큼은 대기만 한다.
- Message가 적고 Consumer를 1개만 운영한다면, Partition은 1개로 충분하다. Topic 전체의 순서도 보장된다.
- 장애 대비를 위해 Partition을 늘릴 필요는 없다. 장애 대비는 replication-factor의 역할이다.
- LAG이 계속 증가하면, 아래의 순서로 확인한다.
  1. 한 건의 처리시간을 줄일 수 있는지 확인한다(ex. DB 조회, 외부 API 호출을 묶어서 처리).
  2. 특정 Partition에만 LAG이 쌓이는지 확인한다. 이 경우 key가 몰린 것이므로, Consumer를 늘려도 해결되지 않는다.
  3. Partition 갯수까지 Consumer를 늘린다.
  4. 그래도 부족하면 Partition을 늘린다. 단, 다시 줄일 수 없고 key의 순서가 섞일 수 있다([Partition 갯수](Kafka.md#partition-갯수)).

## Rebalance
Partition과 Consumer간 연결을 다시한다.

- Rebalance 시점
  - Consumer Group 내 Consumer의 변경
  - Topic에 새로운 Partition이 추가될 때
  - session.timeout.ms이내에 Heartbeat이 응답이 없을 때
  - max.poll.interval.ms 이내에 poll()이 호출되지 않을 경우

- Consumer Rebalancing Protocol
  - Eager Mode
    - 모든 파티션의 할당을 취소하고 [파티션 할당 전략](Kafka.md#파티션-할당-전략partition-assignment-strategy-1)에 따라 재할당
    - 재할당이 끝날 때 까지, Consumer Group 전체의 처리가 멈춘다(Stop The World).
  - Incremental Cooperative Mode
    - 대상이 되는 Consumer들에 대해, 파티션에 따라 점진적으로 Consumer를 할당하면서 Rebalance를 수행

- Next Generation Consumer Rebalance Protocol(KIP-848, Kafka 4.0+)
  - 할당을 Consumer(Leader)가 아닌 Broker(Group Coordinator)가 계산한다.
  - 전체 Consumer를 멈추지 않고, 변경이 필요한 Consumer만 점진적으로 재할당한다.
  - 기본값은 아니며, Consumer에 group.protocol=consumer를 설정해야 한다.

### Rebalance 주의사항
- 처리는 했지만 commit하지 못한 Message는, 새로 할당받은 Consumer가 다시 읽는다. 즉, 중복 처리될 수 있다.
- max.poll.interval.ms를 넘겨 제외된 Consumer가 살아있다면, 새로운 Consumer와 잠시 동안 같은 Message를 처리할 수 있다([Stale Write](Kafka.md#trouble-shooting)).
- 배포할 때마다 Rebalance가 이루어진다([Consumer 배포 전략](Kafka.md#consumer-배포-전략recreate-rollingupdate)).

## 파티션 할당 전략(Partition Assignment Strategy)
하나의 Consumer Group 내, 여러 Consumer들에게 Topic Partition을 어떻게 나눠줄지 결정하는 방식
Consumer Group의 Rebalance 시점에서 중요한 역할을 한다.

- Strategy
  - (Eager)RangeAssignor: Topic 별로, 각 Consumer는 연속적인 범위의 Partition을 받음. Topic이 여러개이면 앞쪽 Consumer에게 몰릴 수 있다.
    ```text
    # Topic: 1개, Partition: 6, Consumer: 2
    Consumer 1: Partition 0,1,2
    Consumer 2: Partition 3,4,5
    ```
  
  - (Eager)RoundRobinAssignor: 모든 Partition을 순환하면서 Consumer에게 균등하게 분배
    ```text
    # Topic: 1개, Partition: 6, Consumer: 2
    Consumer 1: Partition 0,2,4
    Consumer 2: Partition 1,3,5
    ```
    
  - (Eager)StickyAssignor(Kafka 0.11+)
    - 최대한 균등하게 분배하면서, 기존 할당을 최대한 유지한다.
    - 단, Eager Mode이므로 파티션을 전부 반납한 뒤에 다시 할당받는다.
    - **Rebalance Protocol의 Incremental Cooperative는 옮겨야 하는 Partition만 끊고 점진적으로 수행되는 반면, 파티션 할당 전략에서 말하는 Sticky는 일단 모든 Partition 연결을 끊고, 가능한 기존과 동일하게 재연결 한다는데 의미가 있다**
  
  > Kafka Client의 Default는 RangeAssignor, CooperativeStickyAssignor이며, 이 중 RangeAssignor를 우선 사용한다. Spring for Apache Kafka도 별도로 설정하지 않으면 이를 따른다.
  > 
  > CooperativeStickyAssignor는 아직 2025년 05월 기준 70~80% 수준의 이점을 제공하며, 구현복잡도 및 버그 가능성이 높다고 한다.
  > 
  >> props.setProperty(ConsumerConfig.PARTITION_ASSIGNMENT_STRATEGY_CONFIG, StickyAssignor.class.getName());

  - (Incremental Cooperative)CooperativeStickyAssignor: (Kafka 2.4+)
    - 대상이 되는 Consumer들에 대해, 파티션에 따라 점진적으로 Consumer를 할당하면서 Rebalance를 수행
    - 기존 할당을 최대한 유지하면서 필요한 파티션만 재연결

## Consumer 배포 전략(Recreate, RollingUpdate)
K8S의 Deployment로 Consumer를 배포할 때, 기존 Pod을 새로운 Pod으로 교체하는 방식

- RollingUpdate(기본)
  - 새로운 Pod을 띄우고, 준비가 되면 기존 Pod을 내린다.
  - 처리가 완전히 멈추지 않는다. 단, 기존 버전과 새로운 버전이 동시에 처리하며, Pod이 뜨고 내려갈 때마다 Rebalance가 이루어진다.
- Recreate
  - 기존 Pod을 모두 내린 뒤에, 새로운 Pod을 띄운다.
  - 두 버전이 동시에 처리하지 않는다. 단, 새로운 Pod이 뜰 때까지 처리가 멈춘다.
  - 멈춘 동안의 Message는 유실되지 않고 Topic에 쌓이며, 새로운 Pod이 마지막으로 commit한 offset 부터 이어서 처리한다.

```text
# Pod: 1개, Partition: 2개(P0, P1)
RollingUpdate: [old: P0, P1] -> [old: P0][new: P1] -> [new: P0, P1]
Recreate:      [old: P0, P1] -> [Pod 없음]          -> [new: P0, P1]
```

- 선택 기준
  - Recreate
    - 기존 버전과 새로운 버전이 동시에 처리하면 안되는 경우
    - 같은 Application에서 Scheduler가 함께 동작하여, Pod이 2개가 되면 작업이 두번 실행되는 경우
    - 잠시 처리가 지연되어도 괜찮은 경우
  - RollingUpdate
    - 처리가 멈추면 안되는 경우
    - Pod이 여러개라서, Recreate로 멈추는 시간이 부담되는 경우

```yaml
spec:
  replicas: 1
  strategy:
    type: Recreate
```

- 주의사항
  - 종료할 때 KafkaConsumer.close()를 호출해야, Consumer Group에서 바로 빠지고 다른 Consumer가 이어받는다. 호출하지 못하면 session.timeout.ms(기본 45초)가 지나야 Rebalance가 이루어진다.
  - terminationGracePeriodSeconds(기본 30초)내에 종료하지 못하면, 처리중이더라도 강제로 종료된다. commit하지 못한 Message는 다시 처리된다.
  - Recreate는 새로운 버전을 배포할 때만 순서를 보장한다. Pod을 직접 삭제하면, 기존 Pod이 완전히 종료되기 전에 새로운 Pod이 뜰 수 있다.
  - RollingUpdate의 Rebalance를 줄이려면, CooperativeStickyAssignor 또는 [Static Group Membership](Kafka.md#consumer-static-group-membership)을 사용한다.

## Command
```console
[root@kafka-user ~]# kafka-consumer-groups --bootstrap-server localhost:9092 --list
--------------------------------------
- Command
  - Consumer의 group을 조회한다.
```

```console
[root@kafka-user ~]# kafka-consumer-groups --bootstrap-server localhost:9092 --describe --group consumer-group-sample
--------------------------------------
- Command
  - Consumer의 특정 group의 상세정보를 조회한다.
- Option
  - --group
    - 조회할 consumer group의 이름(consumer-group-sample)을 기재한다.
```

- Result
  - CURRENT-OFFSET: Consumer Group이 마지막으로 commit한 offset
  - LOG-END-OFFSET: Partition에 마지막으로 저장된 offset의 다음 값
  - LAG: LOG-END-OFFSET - CURRENT-OFFSET. 아직 처리하지 못한 Message 갯수
    - LAG이 계속 증가하면, Consumer의 처리속도가 부족하거나 멈춘 것이다.

```console
[root@kafka-user ~]# kafka-consumer-groups --bootstrap-server localhost:9092 --group consumer-group-sample --topic topic-sample --reset-offsets --to-earliest --dry-run
--------------------------------------
- Command
  - Consumer의 특정 group이 읽을 offset을 변경한다. Consumer가 모두 중지된 상태에서만 가능하다.
- Option
  - --to-earliest, --to-latest, --to-datetime YYYY-MM-DDTHH:mm:SS.sss
    - 변경할 offset의 위치
  - --dry-run
    - 변경될 결과만 보여준다. 실제로 변경하려면 --execute를 사용한다.
```

# Consumer Static Group Membership
- Consumer Group 내의 Consumer들에게 고정된 id(group.instance.id)를 부여
- Consumer 별로 Consumer Group 최초 조인 시, 할당된 파티션을 그대로 유지하고 Consumer가 shutdown되어도, session.timeout.ms내에 재 기동되면 rebalance가 수행되지 않고 기존의 파티션이 재할당 된다.

# Config
- [Server Lv] Broker와 Topic Lv Config
  - Broker Config는 base가 되는 config이며, Topic별로 설정하고 싶을 때, Topic의 config에서 override할 수 있다.
- [Client Lv] Producer와 Consumer Lv Config

## Command
```console
[root@kafka-user ~]# kafka-configs --bootstrap-server [hostip:port] --entity-type [brokers/topics] --entity-name [broker id/topic name] --all --describe
--------------------------------------
- Command
  - Config 값 확인
```

```console
[root@kafka-user ~]# kafka-configs --bootstrap-server [hostip:port] --entity-type [brokers/topics] --entity-name [broker id/topic name] --alter --add-config property명=value
--------------------------------------
- Command
  - Config 값 설정
```

```console
[root@kafka-user ~]# kafka-configs --bootstrap-server [hostip:port] --entity-type [brokers/topics] --entity-name [broker id/topic name] --alter --delete-config property명
--------------------------------------
- Command
  - Config 값 Unset
```

# Zookeeper(사육사)
분산 시스템간의 정보를 신속하게 공유하기 위한 Coordinator System

- Zookeeper 의 역할
  - Kafka Cluster 내, 개별 Broker의 상태 정보를 관리하며, 분산 시스템에서 Controller Broker를 선출한다. 가장 먼저 들어온 Broker가 선출된다..
    - Controller Broker는 여러 Broker들 사이에서 Partition Leader를 선출하는 역할을 한다.
  - 개별 Broker간 상태 정보의 동기화를 위한 복잡한 Lock 관리 기능을 제공
  - 간편한 디렉토리 구조 기반의 Z Node를 활용
    - Z Node는 Broker들의 중요 정보를 담는다.
    - Broker들은 Zookeeper의 Z Node를 계속 모니터링하며, Z Node에 변경 발생 시, Watch Event가 Trigger되어 변경 정보가 개별 Broker들에게 통보된다.
  - Zookeeper 자체의 Clustering 기능제공

## Option
zookeeper.session.timeout.ms
- 지정된 시간내에 HeartBeat를 받지 못하면, 해당 Broker를 삭제하고, Controller Broker에게 이 사실을 알린다.

## KRaft
Zookeeper 없이 Kafka 스스로 metadata를 관리하는 방식

- Controller 역할을 맡은 서버들이 Raft 합의 알고리즘으로 Leader(Active Controller)를 선출한다.
- metadata는 Z Node가 아닌, internal topic인 __cluster_metadata에 저장한다.
- Kafka 3.3 부터 운영환경에서 사용할 수 있으며, Kafka 4.0 부터 Zookeeper는 제거되고 KRaft만 지원한다.
  - Zookeeper를 사용하는 Cluster는 KRaft로 전환한 뒤에 4.0으로 올릴 수 있다.

# Trouble Shooting
Duplicate Read
- Consumer 1이 record 1,2,3을 처리하고, DB를 저장했지만, Consumer Coordinator가 Group Coordinator에 OffsetCommitRequest 요청을 하기전에 shutdown되었을 때, Rebalance 되면서 다른 Consumer가 다시 읽어서 작업을 진행할 수 있다.
  - Application Level에서 PK Validation으로 resolve 할 수 있다.

Read Loss
- Consumer 1이 처리전에 OffsetCommitRequest을 요청하고, Exception이 발생할 때, Read Loss가 이뤄질 수 있다.
  - 처리를 완료한 뒤에 commit하여 resolve 할 수 있다.

Stale Write
- Consumer 1이 DB에서 값을 읽고 저장하기 전에 오래 멈추면, Partition은 Consumer 2에게 할당된다. Consumer 2가 새로운 값을 저장한 뒤 Consumer 1이 깨어나면, 옛 값으로 덮어쓸 수 있다.
  - 저장할 때 version이나 수정일시를 비교하여, 더 오래된 값이면 저장하지 않도록 resolve 할 수 있다.

Poison Pill
- 항상 실패하는 Message가 있으면, 재시도만 반복하면서 해당 Partition의 뒤에 있는 Message가 모두 멈출 수 있다.
  - 재시도 횟수를 제한하고, 실패한 Message는 [DLT](Kafka.md#retry--dltdead-letter-topic)로 보내어 resolve 할 수 있다.

Rebalance 반복
- 처리시간이 max.poll.interval.ms를 넘으면 Rebalance -> 같은 Message 재처리 -> 다시 초과가 반복될 수 있다.
  - max.poll.records를 줄이거나, max.poll.interval.ms를 늘려 resolve 할 수 있다.

Publish Loss
- DB commit 직후 Message를 보내기 전에 Application이 shutdown되면, DB는 변경되었지만 Message는 보내지지 않는다.
  - [Transactional Outbox Pattern](Kafka.md#transactional-outbox-pattern)으로 resolve 할 수 있다.

# Logging
## Segment
Kafka의 Log Message는 실제로는 segment에 저장이 된다.
segment가 일정 크기(segment.bytes)나 시간(segment.ms)이 되면, 새로운 segment를 만들고 저장한다.

## Retention
Consumer가 읽었더라도 Message는 삭제되지 않으며, 보관 정책에 따라 segment 단위로 삭제된다.

- retention.ms: 보관 시간. 기본은 7일
- retention.bytes: Partition 별 최대 크기. 기본은 -1(제한 없음)
- segment.bytes: segment 파일의 크기. 기본은 1GB
- Consumer가 보관 시간보다 오래 멈춰 있으면, 읽지 못한 Message가 삭제될 수 있다.

## Log Compaction
같은 key의 Message 중 가장 최근 값만 남기는 정책. cleanup.policy=compact로 설정한다(기본은 delete).

```text
# Before
(A, 1) (B, 1) (A, 2) (C, 1) (A, 3)
# After
(B, 1) (C, 1) (A, 3)
```

- 최근 상태만 필요할 때 사용한다. __consumer_offsets가 이에 해당된다.
- value가 null인 Message(tombstone)를 보내면, 해당 key는 삭제된다.

## Command
```console
[root@kafka-user ~]# kafka-dump-log --deep-iteration --files /home/.../sample.log --print-data-log
--------------------------------------
- Command
  - segment 파일(.log)에 저장된 Message를 조회한다.
```
# Kafka Design
## Delivery Semantics
- At most once(최대 한번)
  - 처리 전에 commit한다. 유실될 수 있지만, 중복되지 않는다.
- At least once(최소 한번)
  - 처리 후에 commit한다. 중복될 수 있지만, 유실되지 않는다. 일반적으로 사용하는 방식이다.
- Exactly once(정확히 한번)
  - Kafka Transaction을 사용하며, Kafka에서 읽어 Kafka에 쓰는 경우에 가능하다.
  - DB와 같은 외부 시스템에 저장하는 경우에는, At least once + 멱등 처리로 같은 효과를 낸다.

## Message 설계
- 식별자만 보내는 방식(Event Notification)
  - Consumer는 식별자로 DB의 현재 값을 다시 읽어 처리한다.
  - 순서가 바뀌거나 중복되어도 마지막 결과가 같다. 단, Consumer가 원본 DB를 조회해야 한다.
- 값을 담아 보내는 방식(Event-Carried State Transfer)
  - Consumer가 원본을 조회하지 않아도 된다. 단, 늦게 도착한 옛 값이 새로운 값을 덮어쓰지 않도록 해야 한다.
    ```text
    # 처리 순서가 바뀐 경우(DB의 현재 값: 취소)
    식별자만 보내는 방식: 취소 처리(DB=취소) -> 생성 처리(DB=취소)  => 취소
    값을 담아 보내는 방식: 취소 처리          -> 생성 처리          => 생성(잘못된 값)
    ```
- 멱등 처리(Idempotent Consumer): 같은 Message를 여러번 처리해도 결과가 같도록 한다.
  - 전체를 덮어쓰는 upsert
  - 처리한 Message의 id를 저장하고, 이미 있으면 건너뛴다.

## Retry & DLT(Dead Letter Topic)
정해진 횟수만큼 재시도한 뒤에도 실패한 Message를 별도의 Topic에 보관하는 방식

```text
Topic -> Consumer -> 실패 -> 재시도(n회) -> 실패 -> DLT -> 원인 확인 후 재처리
```

- 실패한 Message를 건너뛰기 때문에, 뒤에 있는 Message가 멈추지 않는다.
- DLT로 보낸 Message는 나중에 재처리되므로, 순서가 보장되지 않는다.
- DLT에 Message가 쌓이는 것을 알 수 있도록 알람을 설정한다.

## Transactional Outbox Pattern
DB 변경과 Message 전송을 하나의 Transaction으로 묶을 수 없는 문제를 해결하는 방식

```text
[Transaction] 업무 테이블 저장 + Outbox 테이블에 Message 저장 -> commit
[별도 Process] Outbox 테이블 조회(또는 CDC) -> Kafka 전송 -> 전송 완료 표시
```

- DB에 저장되었다면, Message는 언젠가 반드시 전송된다.
- 전송 후 완료 표시를 하기전에 shutdown되면 다시 전송되므로, Consumer는 멱등 처리가 필요하다.

## Enterprise Integration Patterns
'기업 통합 패턴'이라는 번역서도 존재한다고 한다.

- Request-Reply Pattern
Kafka 기반의 비동기 메시징 환경에서 일종의 동기식 통신 흐름을 구현하려는 방식
```text
요청하는 쪽(Producer) -- Request --> Request Topic --> 응답하는 쪽(Consumer)
요청하는 쪽(Consumer) <-- Reply Topic <-- Response -- 응답하는 쪽(Producer)
```

  - Kafka는 본래 양방향 통신을 지원하지 않기 때문에, Reply Topic을 별도로 구성해야 한다. 
  - 요청하는 쪽은 ReplyingKafkaTemplate.sendAndReceive(), 응답하는 쪽은 @SendTo를 사용하여 구현할 수 있다.
  - CorrelationId Header로 어떤 요청에 대한 응답인지 구분한다.
  ```java
  @Configuration
  public class KafkaConfigurer {
    @Bean
    public ReplyingKafkaTemplate<String, Request, Response> replyingKafkaTemplate(
            ProducerFactory<String, Request> pf,
            ConcurrentMessageListenerContainer<String, Response> repliesContainer) {
        return new ReplyingKafkaTemplate<>(pf, repliesContainer);
    }
    
    @Bean
    public ConcurrentMessageListenerContainer<String, Response> repliesContainer(
            ConsumerFactory<String, Response> cf) {
        ContainerProperties containerProperties = new ContainerProperties("reply-topic");
        containerProperties.setGroupId("reply-group");
        return new ConcurrentMessageListenerContainer<>(cf, containerProperties);
    }
  }

  @Service
  public class SimpleService {
    @Autowired
    private ReplyingKafkaTemplate<String, Request, Response> replyingKafkaTemplate;

    public Response sendRequest(Request request) throws Exception {
      ProducerRecord<String, Request> record = new ProducerRecord<>("request-topic", request);
      record.headers().add(KafkaHeaders.REPLY_TOPIC, "reply-topic".getBytes());

      RequestReplyFuture<String, Request, Response> future = replyingKafkaTemplate.sendAndReceive(record);
      ConsumerRecord<String, Response> response = future.get(10, TimeUnit.SECONDS); // timeout 설정 가능

      return response.value();
    }
  }
  
  @Component
  public class SimpleConsumer {
    @KafkaListener(topics = "request-topic")
    @SendTo("reply-topic") // 자동으로 응답을 해당 토픽으로 전송
    public Response handleRequest(Request request) {
      // 요청 처리 로직
      return new Response("processed: " + request.getData());
    }
  }
  ```

# Spring for Apache Kafka
## Concurrency
- ConcurrentMessageListenerContainer의 concurrency 갯수만큼 KafkaConsumer가 생성된다. 기본은 1
- Pod 2개, concurrency 3이면 Consumer는 6개이므로, Partition도 6개 이상이어야 모두 처리에 참여한다.

```java
@KafkaListener(topics = "topic-sample", groupId = "consumer-group-sample", concurrency = "3")
public void onMessage(String message) {
  // TODO
}
```

## Error Handling
- DefaultErrorHandler: 별도로 설정하지 않으면, 대기 없이 총 10회 시도한 뒤 ERROR Log를 남기고 다음 Message로 넘어간다.
- DeadLetterPublishingRecoverer: 재시도 후에도 실패한 Message를 DLT로 보낸다.
  - 기본 Topic 이름은 '원본 Topic 이름-dlt'이며, 원본과 같은 번호의 Partition으로 보낸다. 따라서, DLT의 Partition 갯수는 원본 이상이어야 한다.
  - Partition을 음수로 지정하면 Kafka가 Partition을 정하므로, DLT의 Partition을 원본보다 적게 만들 수 있다.

```java
@Bean
public DefaultErrorHandler errorHandler(KafkaOperations<Object, Object> kafkaOperations) {
  DeadLetterPublishingRecoverer recoverer = new DeadLetterPublishingRecoverer(
      kafkaOperations, (record, exception) -> new TopicPartition(record.topic() + "-dlt", -1));

  // 1초 간격으로 2번 재시도(총 3회 시도)
  return new DefaultErrorHandler(recoverer, new FixedBackOff(1000L, 2L));
}
```

# Reference
- https://zbvs.tistory.com/35
- https://kafka.apache.org/documentation
- https://docs.spring.io/spring-kafka/reference
