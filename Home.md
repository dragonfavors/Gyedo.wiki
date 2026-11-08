# Stylet.MvvmToolkit 사용 가이드

ViewModel을 만들면 대응하는 View를 찾아 표시하고, 화면의 활성화·전환·종료를 관리하는 .NET 10 라이브러리입니다. 속성과 명령은 CommunityToolkit.Mvvm을 사용하고, WPF 앱은 Generic Host와 Microsoft DI로 실행합니다.

이 문서는 현재 저장소의 구현을 기준으로 작성했습니다. [원본 Stylet 위키](https://github.com/canton7/Stylet/wiki)의 기능별 구성을 참고했으며, 제거된 Action·StyletIoC 사용법은 포함하지 않습니다.

## 처음 시작한다면

1. [빠른 시작](https://github.com/dragonfavors/Stylet.MvvmToolkit/wiki/Quick-Start): Bootstrapper로 첫 WPF 앱 만들기
2. [커스텀 Main](https://github.com/dragonfavors/Stylet.MvvmToolkit/wiki/Custom-Main): 앱이 진입점과 호스트를 직접 구성하기
3. [호스트와 DI](https://github.com/dragonfavors/Stylet.MvvmToolkit/wiki/Hosting-and-DI): 서비스 등록, 종료, 객체 소유권 이해하기
4. [화면 생명주기](https://github.com/dragonfavors/Stylet.MvvmToolkit/wiki/Screens): VM이 언제 활성화되고 닫히는지 확인하기

## 기능별 문서

| 문서 | 내용 |
|---|---|
| [Toolkit 속성과 명령](https://github.com/dragonfavors/Stylet.MvvmToolkit/wiki/MVVM-Toolkit) | ObservableProperty, RelayCommand, 기존 API 이전 |
| [화면 생명주기](https://github.com/dragonfavors/Stylet.MvvmToolkit/wiki/Screens) | Screen, 초기 활성화, 종료 확인, View 로딩 |
| [화면 전환과 탭](https://github.com/dragonfavors/Stylet.MvvmToolkit/wiki/Conductors) | 단일 화면, 탭, 여러 화면, 뒤로 가기 |
| [View 연결](https://github.com/dragonfavors/Stylet.MvvmToolkit/wiki/ViewManager) | 이름 규칙, View.Model, 캐시, 사용자 지정 탐색 |
| [창과 대화상자](https://github.com/dragonfavors/Stylet.MvvmToolkit/wiki/Windows-and-Dialogs) | WindowManager, 결과 반환, 메시지 박스 |
| [입력 검증](https://github.com/dragonfavors/Stylet.MvvmToolkit/wiki/Validation) | IModelValidator, 자동·비동기 검증, 오류 표시 |
| [메시징](https://github.com/dragonfavors/Stylet.MvvmToolkit/wiki/Messaging) | EventAggregator, 구독 범위, UI 스레드 전달 |
| [스레드와 컬렉션](https://github.com/dragonfavors/Stylet.MvvmToolkit/wiki/Threading-and-Collections) | Execute, BindableCollection, UI 갱신 |
| [기타 도구](https://github.com/dragonfavors/Stylet.MvvmToolkit/wiki/Utilities) | 속성 구독, LabelledValue, 컨버터, 로깅, 디자인 모드 |
| [원본에서 이전](https://github.com/dragonfavors/Stylet.MvvmToolkit/wiki/Migration) | 제거된 API와 대체 방법 |
| [문제 해결과 검증](https://github.com/dragonfavors/Stylet.MvvmToolkit/wiki/Troubleshooting) | 흔한 오류, 테스트, 샘플 목록 |

## 구조와 지원 범위

| 구성 | 대상 | 담당 |
|---|---|---|
| `Stylet.Core` | `net10.0` | Screen, Conductor, 검증, 메시징, 컬렉션 |
| `Stylet` | `net10.0-windows` | WPF View·창 연결, Generic Host 초기화 |
| CommunityToolkit.Mvvm | 코어 의존성 | 속성 변경 알림과 명령 |

WPF를 사용하면 `Stylet`을 참조합니다. 공통 모델만 필요하면 `Stylet.Core`를 참조합니다. 공통 타입의 네임스페이스는 `Stylet`입니다.

현재 지원 범위:

- WPF 지원. Avalonia 어댑터는 아직 없습니다.
- 기본 DI는 Microsoft DI입니다. 자체 컨테이너와 다른 컨테이너 예제는 제거했습니다.
- 창·탭별 DI Scope 자동 관리는 없습니다.
- 대화상자 API는 WPF의 `ShowDialogAsync`이며 호출자가 종료까지 await합니다.
- 검증은 Stylet의 `IModelValidator`, 메시징은 `IEventAggregator`를 사용합니다. Toolkit의 검증·메신저로 자동 교체되지 않습니다.

`Stylet`이라는 패키지 이름과 XAML 주소는 원본과 같습니다. NuGet.org의 원본 패키지를 설치하면 이 포크의 새 API가 생기는 것은 아닙니다. [빠른 시작](https://github.com/dragonfavors/Stylet.MvvmToolkit/wiki/Quick-Start)의 소스 참조 또는 직접 빌드한 패키지를 사용하세요.

[저장소 소개](https://github.com/dragonfavors/Stylet.MvvmToolkit/blob/development/README.md) · [변경 이력](https://github.com/dragonfavors/Stylet.MvvmToolkit/blob/development/CHANGELOG.txt) · [MIT 라이선스](https://github.com/dragonfavors/Stylet.MvvmToolkit/blob/development/LICENSE.txt)
