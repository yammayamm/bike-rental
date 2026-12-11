SRS와 SRA를 기반으로 SDD (System/Software Design Description)을 만든다.
SDD는 IEEE Std 1016:2009 표준을 준용한다.
SDD는 크게 Static Model (--> Class Diagram)과 Dynamic Model (--> Sequence Diagram)으로 구성된다.
Class Diagram과 Sequence Diagram은 OMG UML 2.0 기준을 따라 작성한다.
Dynamic Model-Driven Approach로 디자인을 진행한다. (즉, Sequence Diagrams을 먼저 다 만들고 ClassDiagram을 최종 생성한다.)
각 Use-Case 내용을 참고하여, SSD를 SD(Sequence Diagram)으로 확장 정의하며, I/O 관계가 서로 정확하게 일치해야 한다.
모든 생성된 SD를 반영하는 하나의 Class Diagram을 완성하며, Class Diagram은 Domain Model과 I/O 관계가 정확하게 일치해야 한다.