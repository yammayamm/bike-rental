SDD 를 기반으로 시스템을 구현한다.
C++ 언어로 SDD에서 요구하는 Class Diagram과 Sequence Diagram의 분석된 interaction을 그대로 구현하며 SDD 단계에서 분석되지 않은 class와 Interface 등을 임의로 만들지 않는다.
구현된 코드는 Unit Test와 System Test로 검증한다.
Unit Test는 Google test framework 를 사용하여 최소 10개의 test case로 기능들을 검사한다. 또한 MC/DC를 포함하는 커버리지가 90%이상 달성하는 테스트여야 한다.
System Test는 웹기반 시뮬레이터로 구현하며, 구현된 시스템에 대해 최소 10개 이상의 독립적인 시나리오로 기능 만족 여부를 확인한다. 시스템 테스트는 관련된 스킬을 참조한다.
Coverage Analysis를 포함한 Test Report 문서를 생성한다.