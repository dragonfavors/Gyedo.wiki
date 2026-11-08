# 원본 Stylet에서 이전하기

[문서 목차](https://github.com/dragonfavors/Stylet.MvvmToolkit/wiki)

이 포크는 원본과 API·대상 프레임워크가 다릅니다. 기존 바이너리를 그대로 교체하기보다 참조와 코드를 수정한 뒤 다시 빌드합니다.

## 프로젝트와 DI

| 이전 | 현재 |
|---|---|
| 여러 .NET Framework/.NET 대상 | 코어 net10.0, WPF net10.0-windows |
| 공통 타입이 Stylet.dll에 포함 | 공통 타입은 Stylet.Core.dll, 네임스페이스는 Stylet |
| StyletIoC 및 전용 Bootstrapper | Generic Host + Microsoft DI |
| ConfigureIoC | ConfigureServices(IServiceCollection) |
| Container.Get<T>() | Services.GetRequiredService<T>() |
| [Inject], BuildUp, IInjectionAware | 생성자 주입과 명시적인 초기화 |
| ToAbstractFactory, 자동 타입 등록 | 명시적 서비스 등록과 팩터리 |

Microsoft DI의 객체 소유권은 이전 컨테이너와 다를 수 있습니다. 루트 공급자에서 만든 IDisposable transient, Scope와 Conductor의 중복 폐기를 [호스트와 DI](https://github.com/dragonfavors/Stylet.MvvmToolkit/wiki/Hosting-and-DI) 기준으로 점검합니다.

## 속성과 명령

| 제거한 기능 | 대체 |
|---|---|
| PropertyChangedBase | ObservableObject 또는 ValidatingModelBase |
| SetAndNotify | SetProperty |
| NotifyOfPropertyChange | OnPropertyChanged |
| NotifyOfPropertyChange(() => Name) | OnPropertyChanged(nameof(Name)) |
| 모델 Refresh() | 파생 클래스 안에서 OnPropertyChanged(string.Empty) |
| OnPropertyChanged(string) 재정의 | OnPropertyChanged(PropertyChangedEventArgs) 재정의 후 base 호출 |
| `{s:Action Save}` | `{Binding SaveCommand}` |
| View.ActionTarget | 명령의 바인딩 대상을 명시 |
| CanSave 이름 규칙 | RelayCommand의 CanExecute 설정과 상태 갱신 |
| 샘플의 DelegateCommand | partial 클래스의 [RelayCommand] 메서드 |
| 샘플의 PropertyChanged.Fody | [ObservableProperty]와 명시적인 종속 속성·명령 알림 |

BindableCollection.Refresh는 유지합니다. LabelledValue는 ObservableObject를 직접 상속하며 PropertyChangedDispatcher가 없습니다.

Toolkit 생성 속성이 생겨도 검증은 기존 IModelValidator를 사용합니다. Screen은 ObservableValidator가 아니므로 NotifyDataErrorInfo 특성을 그대로 추가할 수 없습니다.

샘플의 Fody 패키지와 설정 파일은 제거했습니다. 생성 명령의 XAML 바인딩 이름은 유지하지만, RedditBrowser의 `Next()`·`Prev()`와 통합 테스트 앱의 `TestDispatcher()`를 코드에서 호출했다면 각각 `await NextAsync()`·`await PrevAsync()`·`await TestDispatcherAsync()`로 바꿉니다. Toolkit 명령은 `Execute` 호출 자체에서 실행 조건을 검사하지 않으므로 코드에서 직접 호출할 때는 `CanExecute`를 먼저 확인하세요. WPF 명령 바인딩은 버튼의 실행 조건을 확인합니다.

## 비동기 수명주기 이전

동기 Activate/Deactivate/Close, ActivateItem/CloseItem, 수명주기 훅은 제거했습니다. 해당 Async 메서드를 await하고 훅은 Task를 반환하도록 바꿉니다. ActiveItem은 읽기 전용이며 Items의 직접 변경 대신 AddItemAsync/ActivateItemAsync/CloseItemAsync/ClearAsync를 사용합니다. 생성자에서 화면을 열던 코드는 OnInitialActivatedAsync로 옮깁니다. ActivateWith/DeactivateWith/CloseWith/ConductWith는 제거했으며 Conductor 소유 관계 또는 훅 안의 명시적인 await로 대체합니다.

ShowWindow/ShowDialog/ShowMessageBox는 각각 ShowWindowAsync/ShowDialogAsync/ShowMessageBoxAsync로 이전합니다. Bootstrapper 사용자 정의 시작은 StartAsync/LaunchAsync/DisplayRootViewAsync를 사용합니다.

[라이프사이클 상세](https://github.com/dragonfavors/Stylet.MvvmToolkit/wiki/Screens)

## 화면과 View

| 제거·변경한 API | 대체 |
|---|---|
| Screen.State | Screen.ScreenState |
| Screen.TryClose / RequestClose | await Screen.RequestCloseAsync |
| 동기 CanClose 재정의 | CanCloseAsync 재정의 |
| ScreenState.Initial | 새 화면은 Deactivated로 시작 |
| Screen.View / Screen의 AttachView | WPF IViewManager.BindViewToModel / GetView |
| IScreen의 IViewAware 상속 | 분리. IViewAware는 WPF의 선택적 인터페이스 |
| Execute.InDesignMode | WPF DesignMode.IsEnabled |
| BindWeak | Bind/BindAndInvoke와 Unbind |

ScreenExtensions.TryCloseAsync는 종료 확인을 우회하는 하위 상태 전환 API입니다. 일반 종료 요청은 await RequestCloseAsync를 사용합니다.

XAML에서 공통 타입을 `assembly=Stylet`로 직접 참조했다면 `assembly=Stylet.Core`로 바꿉니다. 기존 `https://github.com/canton7/Stylet` XAML 네임스페이스와 WPF 리소스 어셈블리 이름은 유지합니다.

## 시작 방식 선택

- 간단한 앱: [Bootstrapper와 ApplicationLoader](https://github.com/dragonfavors/Stylet.MvvmToolkit/wiki/Quick-Start)
- Main에서 사전 작업과 호스트를 직접 구성: [커스텀 Main](https://github.com/dragonfavors/Stylet.MvvmToolkit/wiki/Custom-Main)

두 방식을 동시에 적용하지 않습니다. 직접 Main을 만들 때는 자동 생성 진입점과 StartupUri를 정리합니다. 호스트 시작·종료를 중복 호출하지 않도록 합니다.

## 아직 제공하지 않는 기능

Avalonia 어댑터, 공통 비동기 대화상자 API, 창·탭별 Scope 자동 관리, VM 종료와 비동기 명령의 자동 취소는 아직 제공하지 않습니다. 원본 문서의 Action·StyletIoC 예제를 현재 API로 혼용하지 마세요.

[변경 이력](https://github.com/dragonfavors/Stylet.MvvmToolkit/blob/development/CHANGELOG.txt)
