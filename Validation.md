# 입력 검증

[문서 목차](https://github.com/dragonfavors/Stylet.MvvmToolkit/wiki)

`Screen`은 `ValidatingModelBase`를 통해 `INotifyDataErrorInfo`를 구현합니다. 검증 규칙은 앱의 `IModelValidator` 구현에 두고, 결과를 `HasErrors`, `GetErrors`, `ErrorsChanged`로 전달합니다.

현재 검증은 Stylet 방식입니다. Toolkit의 ObservableValidator로 바꾼 것이 아니며, Screen에 `[NotifyDataErrorInfo]`를 붙이지 않습니다.

## 검증할 VM

```csharp
using CommunityToolkit.Mvvm.ComponentModel;
using CommunityToolkit.Mvvm.Input;
using Stylet;
using System.Threading.Tasks;

public partial class ProfileViewModel : Screen
{
    [ObservableProperty]
    private string name = "";

    public ProfileViewModel(IModelValidator<ProfileViewModel> validator) : base(validator) { }

    [RelayCommand]
    private async Task SaveAsync()
    {
        if (!await this.ValidateAsync())
            return;
        // 저장 처리
    }
}
```

## 검증 어댑터

```csharp
using Stylet;
using System;
using System.Collections.Generic;
using System.Threading.Tasks;

public sealed class ProfileValidator : IModelValidator<ProfileViewModel>
{
    private ProfileViewModel model = null!;

    public void Initialize(object subject) => this.model = (ProfileViewModel)subject;

    private IEnumerable<string> NameErrors() =>
        string.IsNullOrWhiteSpace(this.model.Name)
            ? new[] { "이름을 입력하세요." }
            : Array.Empty<string>();

    public Task<IEnumerable<string>> ValidatePropertyAsync(string propertyName)
    {
        IEnumerable<string> errors = propertyName == nameof(ProfileViewModel.Name)
            || string.IsNullOrEmpty(propertyName) ? this.NameErrors() : Array.Empty<string>();
        return Task.FromResult(errors);
    }

    public Task<Dictionary<string, IEnumerable<string>>> ValidateAllPropertiesAsync() =>
        Task.FromResult(new Dictionary<string, IEnumerable<string>>
        {
            [nameof(ProfileViewModel.Name)] = this.NameErrors(),
        });
}
```

등록 메서드 안에서 다음처럼 연결합니다.

```csharp
services.AddTransient<IModelValidator<ProfileViewModel>, ProfileValidator>();
```

어댑터는 Initialize에서 VM 인스턴스를 받으므로 보통 Transient로 등록합니다. 여러 VM에 같은 상태 있는 어댑터를 Singleton으로 공유하지 않습니다.

## WPF 오류 표시

```xml
<TextBox Text="{Binding Name, UpdateSourceTrigger=PropertyChanged,
                       ValidatesOnNotifyDataErrors=True}" />
```

실제 오류 문구와 스타일은 WPF Validation.Errors를 사용하는 앱 UI에서 구성합니다.

## 자동 검증과 명시적 검증

- `AutoValidate`는 기본 true이며 파생 클래스에서 설정합니다.
- 속성 변경 알림이 오면 해당 속성을 검증합니다. Toolkit 생성 속성과 종속 속성 알림도 포함합니다.
- `ValidateAsync()`는 전체 검증, `ValidatePropertyAsync(name)`은 특정 속성 검증입니다.
- `HasErrors` 알림 자체는 재검증하지 않아 재귀 호출을 막습니다.
- 수동 오류는 `RecordPropertyError(name, errors)`, 초기화는 `ClearAllPropertyErrors()`로 처리할 수 있습니다.

저장 버튼의 실행 조건을 HasErrors에 연결했다면, 검증 결과 변경 후 명령의 `NotifyCanExecuteChanged()`도 호출해야 합니다. 자동 오류 표시가 명령의 실행 조건까지 자동 갱신하는 것은 아닙니다.

ModelValidation 샘플은 Fody 없이 생성 속성을 사용합니다. `OnValidationStateChanged`에서 `CanSubmit` 변경을 알리고 `Execute.OnUIThread(SubmitCommand.NotifyCanExecuteChanged)`로 제출 버튼을 갱신합니다. 자동 검증을 켜고 끌 때도 같은 알림을 보냅니다. 비밀번호 변경 시 비밀번호 확인 항목을 재검증하는 연결도 유지합니다.

## 비동기 검증 시 주의점

검증 어댑터가 Task를 반환하므로 원격 조회도 구현할 수 있습니다. 속성 변경에서 시작한 자동 검증을 setter 호출자가 await할 수는 없습니다. 저장 직전의 확정 검증에는 `await ValidateAsync()`를 사용합니다.

입력마다 검증이 겹칠 수 있습니다. 이전 요청 취소, 최신 입력에 해당하는 결과인지 확인, 네트워크 예외 처리는 어댑터에서 관리해야 합니다. 검증 오류와 통신 장애를 같은 의미로 취급하지 않도록 정합니다.

알림의 UI 전달은 `PropertyChangedDispatcher` 정책을 따릅니다. 비동기 결과의 처리 스레드를 자동으로 UI 스레드라고 가정하지 않습니다.

[FluentValidation 샘플](https://github.com/dragonfavors/Stylet.MvvmToolkit/blob/development/Samples/Stylet.Samples.ModelValidation/Pages/UserViewModel.cs) · [호스트와 DI](https://github.com/dragonfavors/Stylet.MvvmToolkit/wiki/Hosting-and-DI)
