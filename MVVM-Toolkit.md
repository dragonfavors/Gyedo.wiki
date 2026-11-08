# Toolkit 속성과 명령

[문서 목차](https://github.com/dragonfavors/Stylet.MvvmToolkit/wiki)

공통 코어는 CommunityToolkit.Mvvm 8.4.2를 사용합니다.

```text
ObservableObject → ObservableRecipient → ValidatingModelBase → Screen → Conductor
```

화면 수명주기는 Stylet이 관리하고 속성·명령 구현은 Toolkit을 활용합니다. 검증 없는 일반 모델은 ObservableObject를 직접 상속하면 됩니다.

## 생성 속성

특성을 사용하는 프로젝트에 CommunityToolkit.Mvvm 패키지를 직접 참조하고 클래스를 partial로 선언합니다.

```csharp
using CommunityToolkit.Mvvm.ComponentModel;
using Stylet;

public partial class ProfileViewModel : Screen
{
    [ObservableProperty]
    [NotifyPropertyChangedFor(nameof(Greeting))]
    private string name = "";

    public string Greeting => $"안녕하세요, {this.Name}님";
}
```

`Name`이 생성되며, 값이 바뀌면 `Name`과 `Greeting`의 변경을 알립니다. 실제 값을 바꿀 때는 backing field인 `name` 대신 생성된 `Name` 속성을 사용하세요.

Conductor를 상속한 VM에서도 같은 특성을 사용할 수 있습니다. 중첩 클래스로 작성한다면 바깥 클래스도 partial이어야 합니다.

## 직접 작성하는 속성

```csharp
private string name = "";
public string Name
{
    get => this.name;
    set => this.SetProperty(ref this.name, value);
}
```

추가 알림은 `OnPropertyChanged(nameof(Name))`으로 보냅니다. 모델의 모든 속성을 갱신하려면 파생 클래스 안에서 `OnPropertyChanged(string.Empty)`를 호출합니다. 예전 `SetAndNotify`, `NotifyOfPropertyChange`, 모델의 `Refresh()`는 제거했습니다.

## 생성 명령

아래는 저장 동작을 연결하는 형태의 예입니다.

```csharp
using CommunityToolkit.Mvvm.ComponentModel;
using CommunityToolkit.Mvvm.Input;
using Stylet;

public partial class EditorViewModel : Screen
{
    [ObservableProperty]
    [NotifyCanExecuteChangedFor(nameof(SaveCommand))]
    private string name = "";

    private bool CanSave() => !string.IsNullOrWhiteSpace(this.Name);

    [RelayCommand(CanExecute = nameof(CanSave))]
    private void Save()
    {
        // 저장 처리
    }
}
```

```xml
<Button Content="저장" Command="{Binding SaveCommand}" />
```

`CanSave`라는 이름만으로 자동 연결되지 않습니다. `CanExecute`를 명시하고, 조건이 달라질 때 생성 특성 또는 `SaveCommand.NotifyCanExecuteChanged()`로 갱신합니다.

샘플과 통합 테스트 앱의 자체 `DelegateCommand`는 제거했습니다. 생성 명령의 이름은 기존 XAML 바인딩과 같으며, 매개변수가 있는 메서드는 해당 타입의 명령을 생성합니다. 예를 들어 `RemoveEmployee(EmployeeModel item)`은 `RemoveEmployeeCommand`를 생성하고 XAML의 `CommandParameter`를 받습니다.

Fody가 사용되던 ModelValidation과 RedditBrowser도 `[ObservableProperty]`로 전환했습니다. Fody 패키지와 `FodyWeavers` 설정은 더 이상 필요하지 않습니다. Fody가 추론하던 종속 속성은 `[NotifyPropertyChangedFor]`, 버튼 상태는 `[NotifyCanExecuteChangedFor]` 또는 직접 알림으로 연결합니다. 샘플 프로젝트의 Toolkit 직접 참조는 `Samples/Directory.Build.props`에서 공통으로 제공합니다.

## 비동기 명령

Task 반환 메서드에 RelayCommand를 붙이면 비동기 명령을 생성합니다. 다음은 VM 안에 작성하는 예입니다.

```csharp
[RelayCommand(IncludeCancelCommand = true)]
private async Task LoadAsync(CancellationToken cancellationToken)
{
    try
    {
        await Task.Delay(1000, cancellationToken);
        // 실제 데이터 조회와 UI 갱신으로 교체
    }
    catch (OperationCanceledException) when (cancellationToken.IsCancellationRequested)
    {
        // 사용자가 요청한 취소
    }
}
```

`LoadCommand`와 `LoadCancelCommand`를 사용할 수 있습니다. `System`, `System.Threading`, `System.Threading.Tasks`를 추가합니다. 업무 예외는 명령에서 처리하고, 취소와 오류를 구분하세요.

RedditBrowser의 `NextAsync`·`PrevAsync`는 각각 `NextCommand`·`PrevCommand`를 생성합니다. 명령의 `IsRunning`·`ExecutionTask`로 실행 상태를 확인할 수 있고, 기본 설정에서는 실행 중인 같은 명령의 재실행이 제한됩니다. 다른 명령과의 동시 실행이나 예외 처리 정책까지 자동으로 정해 주지는 않습니다.

Screen을 닫는다고 명령이 자동 취소되지는 않습니다. 종료 정책에 따라 `LoadCommand.Cancel()`을 호출하거나 `CanCloseAsync`에서 작업 종료를 조율합니다.

화면 로딩 자체는 [비동기 활성화 훅](https://github.com/dragonfavors/Stylet.MvvmToolkit/wiki/Screens#비동기-훅-작성)으로 구현할 수 있습니다. 훅에 전달되는 토큰은 비활성화·종료 때 취소되며 `ActivateAsync` 또는 `ActivateItemAsync` 호출로 완료를 기다립니다. 별도 명령도 같은 수명에 연결하려면 활성화 이후의 `ActivationCancellationToken`과 명령 토큰을 연결합니다. 명령의 실행 상태와 오류는 계속 해당 명령에서 관리합니다.

## 검증과 스레드

생성 속성과 SetProperty 모두 ValidatingModelBase의 검증 경로를 거칩니다. 하지만 Screen은 ObservableValidator가 아니므로 `[NotifyDataErrorInfo]`를 사용할 수 없습니다. [입력 검증](https://github.com/dragonfavors/Stylet.MvvmToolkit/wiki/Validation)을 참고하세요.

`PropertyChangedDispatcher`는 Screen/ValidatingModelBase의 PropertyChanged·ErrorsChanged 알림에 적용됩니다. PropertyChanging, 생성 변경 훅, 명령 상태 알림을 모두 UI 스레드로 옮겨 주지는 않습니다. [스레드와 컬렉션](https://github.com/dragonfavors/Stylet.MvvmToolkit/wiki/Threading-and-Collections)의 방식으로 UI 변경 작업 자체를 조율하세요.

[Hello 샘플](https://github.com/dragonfavors/Stylet.MvvmToolkit/blob/development/Samples/Stylet.Samples.Hello/ShellViewModel.cs) · [RedditBrowser 명령](https://github.com/dragonfavors/Stylet.MvvmToolkit/blob/development/Samples/Stylet.Samples.RedditBrowser/Pages/PostsViewModel.cs)
