## 맵

* aka 해시, dictionary
* key/value 형태의 저장소이다.
* Map 인터페이스의 구현
* 자바 컬랙션 API중 하나이지만 Collection 인터페이스를 구현하지 않음.
* 키 값은 트리 상에서 한 번만 나타난다. (uniqe 함) 키를 다시 삽입하면 원본 키의 값은 덮어씌워짐.

### HashMap

* Map 인터페이스를 구현하는 가장 일반적인 클래스 HashMap 
예) Map<String, String> = new HashMap<>();
* 해시 테이블을 자바로 구현한 클래스
* key/value 쌍을 나타내는 Entry라는 내부 클래스를 가짐.
* 두개의 같은 인스턴스는 같은 hashCode 메서드 값을 반환한다.
* 많은 원소를 사용할 것이라고 파악된다면 처음 맵을 만들때 테이블의 크기를 적당한 크기로 초기화하는 것이 좋다.

### TreeMap

* 이진 트리자료구조를 이용한다.
* 각 노드가 key/value 쌍이 된다.
* hashCode 메서드는 사용되지 않음. (정렬되어 저장되므로)
* 검색, 삭제, 삽입 등 모든 동작은 O(log n)의 처리 성능을 보인다.

### HashMap, TreeMap의 차이점

* TreeMap에서는 컬렉션이 순서대로 저장하여 키의 순서가 보존
* HashMap클래스에서는 순서가 보존되지 않는다.

### LinkedhashMap

* HashMap 클래스와 같은 방식으로 작동한다.
* 원소의 검색에 O(1)의 성능을 발휘한다.

### ConcurrentHashMap

* 맵 인스턴스를 많은 스레드에서 공유하고자 한다면 유용한 자료구조(thread safe)
* Size 메서드는 맵의 예상크기를 반환한다.

## 집합

* 집합은 중복을 호용하지 않는 순서 없는 객체들의 모음이다.
* Set 인터페이스의 구현
* HashSet, TreeSet, LinkedhashSet등으로 구현 가능하다.
* ConcurrentHashSet 구현은 없지만 Collection 클래스의 netSetFromMap static 메소드를 이용 할 수 있다.

### HashSet
* HashMap을 기반으로 구현하여 값을 키로 저장한다. 값에는 객체를 나타냄.