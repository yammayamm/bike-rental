---
name: SSD (System Sequence Diagram) 작성 방법
description: 요구사항 분석 때, SSD (System Sequence Diagram)을 표기하는 방법과 그 내용을 정의한다.
---

SSD는 각각의 Use Case로 부터 도출한다.
SSD의 외부 Actor는 Use Case Diagram의 내용과 일치해야 한다.
SSD를 작성하는 목적은 개발하는 Software(System)이 외부에 제공하는 Interface를 구성하는 System Operations을 찾는 것이다.
System Operation은 개발하는 Software(System)이 직접 구현하여 외부의 Actor에게 제공하는 System Operation으로 한정한다. Recursive나 외부 Actor가 제공하는 API 호출은 System Operation이 아니다.
외부 Actor가 제공하는 API 호출도 SSD에 표현하되, 이 API는 SRA에서 작성된 System Context Diagram에 표현(정의)되어 있어야 한다.