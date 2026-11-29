## 15. Class Diagram - TUI
앞서 설명한 요구사항과 UML을 기반으로, 실제 구현에 필요한 Class Diagram을 설계해 봤습니다.

Class Diagram은 크게 유저 인터페이스를 담당하는 TUI 영역과 실제 작업을 수행하는 Agent System 영역으로 분리 했습니다.

먼저 TUI 영역 입니다.

## 16. Class Diagram - TUI
TUI는 Python의 Textual 프레임워크를 기반으로 설계 했습니다.

ChatInterface는 Textual의 App을 상속받아 사용자 입력과 화면 구성을 담당하고, ChatMessage는 Label을 상속받아 사용자 요청과 Agent 응답을 화면에 표시합니다.

## 17. Class Diagram - TUI
Agent의 특성상 LLM 요청이나 도구 실행에는 상당한 시간이 소요될 수 있습니다.

따라서 UI 스레드에서 직접 Agent를 실행하지 않고, Textual의 Worker를 활용해 별도의 스레드에서 AgentExecutor를 실행하도록 설계 했습니다.

이를 통해 작업 중에도 화면을 갱신하거나 사용자로부터 중단 요청을 받을 수 있습니다.

이때 AgentExecutor는 프로그램이 시작될 때 한 번만 생성되며, ChatInterface는 해당 객체의 참조를 보관하도록 설계했 습니다.

## 18. Class Diagram - TUI
다음으로 Observer 패턴을 적용한 사례입니다.

해당 패턴은 이벤트를 발생시키는 객체와 이벤트를 처리하는 객체 사이의 의존성을 줄이기 위해 적용했습니다.

AgentExecutor는 UI를 직접 참조하지 않고, 작업 진행 상황을 AgentEvent로 생성하여 등록된 AgentObserver에 전달합니다.

AgentObserver를 구현한 TuiCallback은 해당 이벤트를 화면에 출력하고, FileLogCallback은 로그로 기록하는 역할을 담당합니다.

이러한 구조를 통해 Agent와 UI 사이의 의존성을 줄이고, AgentExecutor의 구현을 변경하지 않고도 새로운 출력 방식을 추가할 수 있도록 설계했습니다.

## 19. Class Diagram - Agent
다음은 실제 개발 작업을 수행하는 Agent System 입니다.

Agent System은 작업의 흐름을 제어하는 Agent Core와 실제 도구를 실행하는 Tools 영역으로 구분 헀습니다.

## 20. Class Diagram - Agent
핵심 클래스는 AgentExecutor 입니다.

AgentExecutor는 직접 LLM과 통신하거나 파일을 수정하는 것이 아니라, 각 객체에 작업을 위임하고 전체 실행 흐름을 제어합니다.

ProjectContext는 시스템 프롬프트와 사용자 요청, LLM의 응답, 도구 실행 결과를 관리합니다.

LLMClient는 Context를 외부 LLM API에 전달하고, 응답을 시스템에서 사용할 수 있는 형태로 반환합니다.

즉, 실행 흐름의 제어, 문맥 관리, 외부 API통신을 각각 독립된 클래스로 분리했 습니다.

## 21. Class Diagram - Agent
LLM이 특정 도구의 실행을 요청하면 AgentExecutor는 이를 ToolManager에 전달합니다.

ToolManager는 등록된 도구를 관리하고, 요청된 이름에 해당하는 Tool 객체를 찾아 실행합니다.

이때 ToolManager는 구체적인 FileTool이나 CommandTool이 아닌 추상 클래스 Tool을 찹조합니다.

따라서 새로운 종류의 도구를 추가하더라도 AgentExecutor의 실행 로직을 변경할 필요가 없습니다.

## 22. Class Diagram - Agent
도구 실행 부분에는 TemplateMethod 패턴을 적용했 습니다.

추상클래스인 Tool의 execute메서드에서 SecurityManager를 통해 권한을 검사하고, 허용된 경우에 만 하위 클래스의 perform메서드를 호출합니다.

FileTool은 프로젝트의 파일 조회와 수정을 담당하고, CommandTool은 허용된 Git 명령의 실행을 담당합니다.

이를 통해 각 도구의 실제 기능은 독립적으로 구현하면서도, 모든 도구에 동일한 보안 절차를 적용할 수 있도록 설계했 습니다.

## 23. Class Diagram - Agent
마지막으로 객체 간에 데이터를 전달하기 위한 자료형을 정의했습니다.

Message와 LLMResponse는 모델과의 메시지 교환에 사용되고, ToolCall과 ToolResult는 도구의 요청과 실행 결과를 표현합니다.

특히 ToolCall과 ToolResult는 ID를 통해 서로 대응되도록 설계했습니다.

최종적으로 AgentExecutor는 작업의 종료 상태와 요약, 변경된 파일 목록을 TaskResult로 반환합니다.

## 24. 실행 시연 및 설계 평가
다음은 실행 시연 및 설계 평가입니다.

클래스 다이어그램을 기반으로 AI 에이전트를 활용해 실제 동작하는 Coding Agent를 구현했고, 팀원들의 2차 검수를 통해 주요 클래스와 관계가 유지되는지 확인했습니다.

다만 AgentExecutor의 AgentEvent 생성과 ChatInterface의 TuiCallback 생성에 대한 의존 관계가 다이어그램에서 생략되어 있었습니다. 이를 설계의 보완 사항으로 판단했습니다.

시간 관계상 영상은 생략하고, 발표 후 여유가 있다면 보여드리겠습니다.

## 25. Sequence - TUI
Sequence Diagram도 TUI와 Agent 를 구분하여 설명하겠습니다.

## 26. - Sequence - TUI

프로그램이 시작되면 ChatInterface는 on_mount 메서드를 통해 자신의 TuiCallback을 AgentExecutor의 Observer로 등록합니다.

## 27. - Sequence - TUI

이후 사용자가 요청을 입력하면 ChatInterface는 run_worker를 호출합니다.

생성된 Worker는 별도의 스레드에서 AgentExecutor의 run 메서드를 실행합니다.

이 시점부터 화면을 처리하는 UI 스레드와 실제 작업을 수행하는 Worker 스레드가 분리됩니다.

## 28. - Sequence - TUI

AgentExecutor는 작업을 수행하는 동안 LLM 요청이나 도구 실행 등의 이벤트를 발생시킵니다.

TuiCallback은 이벤트를 전달받고, Textual의 call_from_thread 메서드를 통해 UI 스레드에서 render_event가 실행되도록 합니다.

이 과정은 Agent의 작업이 종료될 때까지 이벤트가 발생할 때마다 반복됩니다.

## 29. - Sequence - TUI

작업이 종료되면 AgentExecutor는 Worker에 TaskResult를 반환합니다.

ChatInterface는 Worker의 상태 변경 이벤트를 통해 이를 전달받고, 최종 종료 상태와 작업 요약, 변경된 파일 목록을 화면에 출력합니다.

## 30. - Sequence - Agent Loop
이번엔 Agent System의 Sequence Diagram 입니다.

## 31. - Sequence - Agent Loop

먼저 AgentExecutor의 run 메서드가 호출되면 새로운 작업을 위해 ProjectContext를 초기화하고, 시스템 프롬프트와 사용자의 요청을 추가합니다.

이후 ToolManager로부터 LLM이 사용할 수 있는 도구의 Schema를 가져옵니다.

## 32. - Sequence - Agent Loop

AgentExecutor는 현재까지 누적된 메시지와 도구의 Schema를 LLMClient에 전달합니다.

LLMClient가 외부 LLM으로부터 응답을 받으면, AgentExecutor는 해당 응답을 다시 ProjectContext에 추가합니다.

## 33. - Sequence - Agent Loop

LLM의 응답에 도구 호출 요청이 포함되어 있다면, AgentExecutor는 ToolManager를 통해 요청된 도구를 실행합니다.

도구의 실행 결과는 다시 ProjectContext에 추가되며, 다음 LLM 요청에 함께 전달됩니다.

예를 들어 LLM이 파일 읽기를 요청했다면, 다음 요청에서는 읽어 온 파일의 내용을 기반으로 코드 수정 여부를 판단할 수 있습니다.

이처럼 Agent는 미리 정해진 작업 순서를 실행하는 것이 아니라, 이전 도구의 실행 결과에 따라 다음 작업을 결정하는 구조로 동작합니다.

이 과정은 LLM이 작업이 완료되었다고 판단하여 finishReason이 stop인 최종 응답을 반환할 때까지 반복됩니다.

이때 AgentExecutor는 추가적인 도구 호출 요청이 없는지 확인하고, 최종 응답 내용과 함께 작업 상태를 COMPLETED로 전환합니다.

또한 무한 반복을 방지하기 위해 LLM 호출 횟수를 최대 50회로 제한했습니다.

이외의 구체적인 작업 종료 조건은 다음 State Machine Diagram에서 설명하겠습니다.

## State machine Diagram
앞선 시퀀스 다이어그램에서는 하나의 사용자 요청을 처리하는 Agent Loop의 실행 과정을 설명했습니다.

이번 State Machine Diagram에서는 개별 작업의 상태 변화와, 작업이 종료된 이후 다음 사용자 요청을 처리하는 흐름을 설명하겠습니다.

AgentExecutor는 최초에 IDLE 상태에서 시작하며, 사용자의 요청이 들어오면 새로운 Context를 구성하고 RUNNING 상태로 전환됩니다.

RUNNING 상태에서는 앞서 설명한 Agent Loop가 수행되며, 실행 결과에 따라 크게 네 가지 종료 상태로 전환됩니다.

첫 번째는 LLM이 최종 응답을 반환한 COMPLETED 상태입니다.

두 번째는 사용자의 중단 요청에 따른 STOPPED 상태입니다.

세 번째는 무한 반복을 방지하기 위해 설정한 최대 50회의 LLM 호출 한도에 도달한 ITERATION_LIMIT 상태입니다.

마지막은 예상하지 못한 모델 응답이나 실행 오류가 발생한 ERROR 상태입니다.

여기서 중요한 점은 개별 작업의 종료가 프로그램 자체의 종료를 의미하지 않는다는 것입니다.

작업이 종료되더라도 새로운 사용자 요청이 들어오면 Context를 다시 구성하고 RUNNING 상태로 전환됩니다.

---

# 질문1. 옵저버 패턴 설명
TuiCallback과 FileLogCallback은 AgentObserver 인터페이스를 구현한 클래스입니다.

프로그램이 시작되면 ChatInterface는 Callback 객체를 생성하고, AgentExecutor의 Observer 리스트에 등록합니다.

이후 AgentExecutor가 LLM을 호출하거나 도구를 실행할 때, 이벤트의 종류와 내용을 담은 AgentEvent 객체를 생성합니다.

AgentExecutor는 등록된 Observer 리스트를 순회하면서 각 객체의 on_event 메서드를 호출하고, AgentEvent를 전달합니다.

TuiCallback은 전달받은 이벤트를 통해 ChatInterface의 화면을 갱신하고, FileLogCallback은 등록되어 있다면 로그를 기록합니다.

# 질문2. 클래스 다이어그램과 실제 구현이 완전히 일치하나요?

설계한 클래스와 주요 연관 관계는 유지했지만, AgentExecutor의 AgentEvent 생성과 ChatInterface의 TuiCallback 생성에 대한 의존 관계가 생략되어 있습니다.

두 경우 모두 객체를 멤버 변수로 보관하는 것이 아니라 생성하여 사용하는 관계이므로, 기존 구조를 변경하지 않고 점선 의존 관계를 추가해 보완할 수 있습니다.
