# 문제 해결과 검증

[문서 목차](https://github.com/dragonfavors/Stylet.MvvmToolkit/wiki)

## 자주 만나는 문제

| 증상 | 확인할 내용 |
|---|---|
| View를 찾지 못함 | ViewModel/View 이름·네임스페이스·검색 어셈블리. 기본 MainWindow와 MainWindowViewModel은 바로 대응하지 않음 |
| ViewManager 리소스가 없다는 오류 | ApplicationLoader 또는 StartStyletAsync를 통해 초기화했는지 |
| ContentControl에 화면을 넣을 수 없음 | 자식 View가 Window가 아닌 UserControl 등인지 |
| 같은 화면을 두 곳에 넣을 때 부모 오류 | 동일 Screen 인스턴스의 View를 동시에 두 위치에 붙이지 않았는지 |
| 생성 속성·명령을 찾을 수 없음 | Toolkit 직접 참조, partial 선언, 이름 규칙, 생성기 진단 메시지 |
| 버튼 활성화 상태가 갱신되지 않음 | NotifyCanExecuteChangedFor 또는 명령의 NotifyCanExecuteChanged 호출 |
| 비동기 화면 로딩이 실패함 | await한 ActivateAsync/ActivateItemAsync의 예외·취소 확인 |
| 다시 활성화해도 로딩이 시작되지 않음 | 이전 훅이 취소를 무시한 채 끝나지 않았는지, 훅 안에서 자기 상태 전환을 다시 기다리지 않는지 |
| 서비스를 생성할 수 없음 | 생성자 의존성을 모두 등록했는지. 자동 등록에 의존하지 않는지 |
| Singleton에서 Scoped 서비스 오류 | 수명을 맞추거나 명시적인 Scope/팩터리를 사용했는지 |
| RequestCloseAsync에서 부모 오류 | Conductor 또는 WindowManager로 연결된 화면인지 |
| 닫기가 거절됨 | CanCloseAsync와 자식 화면의 종료 조건 |
| 커스텀 Main이 중복되었다는 오류 | StartupObject, App.xaml의 ApplicationDefinition 제거와 Page 등록 |
| 앱 종료 후 정리가 끝나지 않음 | Application.Shutdown 직접 호출 또는 OnExit의 async void 정리에 의존하는지 |
| UI가 멈춤 | UI에서 Wait/Result로 막은 작업이 다시 Dispatcher를 기다리는지 |

## 테스트와 빌드

저장소 루트에서 실행합니다.

```powershell
dotnet test Stylet.Core.Tests/Stylet.Core.Tests.csproj
dotnet test StyletUnitTests/StyletUnitTests.csproj
dotnet build Stylet.sln
dotnet build Samples/Stylet.Samples.sln
```

공통 테스트는 net10.0이며 Windows Desktop 런타임을 요구하지 않습니다. WPF 테스트·샘플은 Windows에서 실행합니다. WPF 테스트는 STA에서 순차 실행하도록 설정되어 있습니다.

패키지 복원이 실패하면 SDK와 NuGet 원본의 접근 권한을 확인하세요. 이 포크의 API를 테스트하면서 원본 Stylet 패키지를 참조하고 있지 않은지도 확인합니다.

## 샘플 선택

| 샘플 | 확인할 기능 |
|---|---|
| [Hello](https://github.com/dragonfavors/Stylet.MvvmToolkit/tree/development/Samples/Stylet.Samples.Hello) | Toolkit 속성·명령, 메시지 박스 |
| [CustomStartup](https://github.com/dragonfavors/Stylet.MvvmToolkit/tree/development/Samples/Stylet.Samples.CustomStartup) | 직접 작성한 Main, 앱 소유 호스트 |
| [HelloDialog](https://github.com/dragonfavors/Stylet.MvvmToolkit/tree/development/Samples/Stylet.Samples.HelloDialog) | 대화상자와 결과 반환 |
| [TabNavigation](https://github.com/dragonfavors/Stylet.MvvmToolkit/tree/development/Samples/Stylet.Samples.TabNavigation) | OneActive 탭 |
| [NavigationController](https://github.com/dragonfavors/Stylet.MvvmToolkit/tree/development/Samples/Stylet.Samples.NavigationController) | 앱의 탐색 서비스와 VM 팩터리 |
| [MasterDetail](https://github.com/dragonfavors/Stylet.MvvmToolkit/tree/development/Samples/Stylet.Samples.MasterDetail) | 목록 선택과 상세 화면 |
| [ModelValidation](https://github.com/dragonfavors/Stylet.MvvmToolkit/tree/development/Samples/Stylet.Samples.ModelValidation) | Toolkit 생성 속성, FluentValidation 어댑터, 제출 버튼 상태 갱신 |
| [OverridingViewManager](https://github.com/dragonfavors/Stylet.MvvmToolkit/tree/development/Samples/Stylet.Samples.OverridingViewManager) | 사용자 지정 View 탐색 |
| [DesignMode](https://github.com/dragonfavors/Stylet.MvvmToolkit/tree/development/Samples/Stylet.Samples.DesignMode) | XAML 디자이너 지원 |
| [RedditBrowser](https://github.com/dragonfavors/Stylet.MvvmToolkit/tree/development/Samples/Stylet.Samples.RedditBrowser) | Toolkit 생성 속성·비동기 명령, 메시징·복합 화면. 외부 서비스 상태에 영향을 받음 |

Fody 의존성과 설정 파일은 제거했습니다. RedditBrowser의 오래된 Newtonsoft.Json 간접 의존성에는 NuGet 취약성 경고가 남아 있습니다. 해당 샘플을 앱에 가져갈 때 패키지와 동작을 별도로 확인합니다.

`SampleToolkitTests`는 외부 Reddit API 호출 없이 입력·선택 변경에 따른 버튼 상태, 페이지 이동 명령의 실행 상태, 비밀번호 확인 재검증, 제출 버튼 알림의 디스패처 전달을 검증합니다.

## 범위와 제한

- 수명주기 API와 훅은 비동기로 통일했습니다. 상태 전환·종료·탐색 호출은 await하고, 임의의 백그라운드 작업은 앱이 별도로 정리합니다.
- 현재 창·대화상자 구현은 WPF용입니다.
- 비활성화는 객체 폐기가 아닙니다. DI Scope, 구독, 작업 취소는 소유권에 맞춰 관리합니다.
- 직접 UI 스레드를 여러 개 만들거나 두 UI 호스트를 한 프로세스에 섞는 구성은 별도 설계가 필요합니다. Execute는 현재 전역 Dispatcher를 사용합니다.

동작을 확인할 때는 상태 전환, 종료 거절, View 재사용·해제, 호스트 정리 순서를 각각 살펴보세요. 테스트가 통과했다고 외부 API·장치가 필요한 샘플의 실제 환경까지 검증된 것은 아닙니다.
