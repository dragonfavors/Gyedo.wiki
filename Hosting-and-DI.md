# Generic Host와 DI

[문서 목차](https://github.com/dragonfavors/Stylet.MvvmToolkit/wiki)

기본 DI는 `Microsoft.Extensions.DependencyInjection`입니다. 호스트가 설정·로깅·서비스 시작과 종료를 관리합니다. `Stylet.Core`에는 DI 컨테이너나 Generic Host 구현이 없습니다.

## Bootstrapper로 등록하기

```csharp
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.Hosting;

namespace DemoApp;

public class Bootstrapper : Stylet.Bootstrapper<ShellViewModel>
{
    protected override void ConfigureHost(HostApplicationBuilder builder)
    {
        // builder.Configuration, builder.Logging, 호스트 옵션 구성
    }

    protected override void ConfigureServices(IServiceCollection services)
    {
        // 예: services.AddSingleton<IDataService, DataService>();
        // 예: services.AddHostedService<BackgroundWorker>();
    }
}
```

`ConfigureHost`와 `ConfigureServices`에서 앱 서비스를 등록한 다음, 빠진 기본 서비스를 `TryAdd`로 채웁니다. 같은 서비스 타입을 명시적으로 등록하면 앱의 등록을 사용합니다. 기본 Bootstrapper는 서비스 구성과 Scope 유효성 검사를 켭니다.

| 기본 등록 | 수명 |
|---|---|
| 루트 VM | 기본 Singleton. 앱이 등록한 구현·팩터리가 있으면 사용 |
| ViewManager / IViewManager | Singleton |
| IWindowManager | Singleton |
| IEventAggregator | Singleton |
| IMessageBoxViewModel | Transient |

`IConfiguration`, `ILogger<T>`, `IOptions<T>`, `IHostApplicationLifetime`도 생성자로 주입할 수 있습니다. 클래스가 필요한 서비스만 생성자로 받도록 작성하세요.

## 설정 파일

기본 Bootstrapper의 설정 기준 경로는 실행 파일 디렉터리입니다. `appsettings.json`을 사용할 때 앱 프로젝트에서 출력 디렉터리로 복사합니다.

```xml
<ItemGroup>
    <None Update="appsettings.json" CopyToOutputDirectory="PreserveNewest" />
</ItemGroup>
```

커스텀 Main은 앱이 호스트 빌더의 경로와 설정을 정합니다. 기존 Stylet 내부 로깅과 Generic Host 로깅의 차이는 [기타 도구](https://github.com/dragonfavors/Stylet.MvvmToolkit/wiki/Utilities)를 참고하세요.

## 생성과 폐기의 책임

| 생성 방식 | 폐기 책임 |
|---|---|
| DI가 타입 또는 등록 팩터리로 생성 | 해당 컨테이너/Scope |
| `AddSingleton(instance)`로 전달한 기존 객체 | 그 객체를 만든 호출자 |
| 컨테이너 밖에서 `new` 또는 `ActivatorUtilities`로 생성 | 호출자 또는 화면 소유자 |

`GetInstance(Type)`은 등록된 서비스를 먼저 조회합니다. 미등록 구체 타입은 `ActivatorUtilities`로 생성하지만, 생성자 의존성까지 자동 등록하지는 않습니다. View는 이 경로로 생성할 수 있습니다.

Conductor의 `DisposeChildren` 기본값은 `true`입니다. DI가 소유한 VM을 자식으로 넣을 때는 `false`로 바꾸고 Scope에서 정리해야 중복 폐기를 피할 수 있습니다. `false`만 설정한다고 Scope가 자동으로 만들어지거나 해제되지는 않습니다.

창·탭별 Scope 자동 관리는 없습니다. 대화상자처럼 종료 지점이 명확한 작업은 호출 측이 범위를 소유할 수 있습니다. 다음은 호출 메서드 안의 예입니다.

```csharp
await using var scope = services.CreateAsyncScope();
var editor = scope.ServiceProvider.GetRequiredService<EditorViewModel>();
bool? accepted = await windows.ShowDialogAsync(editor);
// 대화상자가 닫힌 후 scope가 VM과 종속 서비스를 정리합니다.
```

`services`는 `IServiceProvider`, `windows`는 `IWindowManager`이며 EditorViewModel은 해당 Scope에서 사용할 수 있도록 등록합니다. 이 예는 VM의 의존성 범위입니다. 현재 기본 ViewFactory까지 자동으로 같은 Scope를 전달하는 기능은 없습니다.

## 호스트 생명주기

```text
호스트 구성 → Hosted Service.StartAsync 완료 → 루트 화면 표시
종료 결정 → Hosted Service.StopAsync 완료 → 호스트 폐기 → WPF 종료
```

- Bootstrapper를 직접 실행하면 `StartAsync`, `StopAsync`/`DisposeAsync`를 사용합니다.
- 앱 소유 호스트는 [StartStyletAsync / ShutdownStyletAsync](https://github.com/dragonfavors/Stylet.MvvmToolkit/wiki/Custom-Main)를 사용합니다.
- 시작은 한 번만 수행하며, 같은 시작·중지 요청은 내부 작업을 공유합니다.
- 시작 실패 시 생성된 호스트를 정리하고 첫 화면을 표시하지 않습니다.
- 정상 종료는 원래 `OnLastWindowClose` 또는 `OnMainWindowClose` 정책을 따릅니다. 대기 중 WPF가 먼저 끝나지 않도록 내부적으로 `OnExplicitShutdown`을 사용합니다.
- 원래 `OnExplicitShutdown`인 앱은 종료를 직접 요청해야 합니다.
- `Application.Shutdown()` 직접 호출은 비동기 정리를 우회합니다. 동기 `Dispose()`도 강제 종료 시 자원 해제용입니다.

앱 전체의 비동기 정리는 `IHostedService.StopAsync` 등에 둡니다. WPF `OnExit`에서 새 비동기 작업을 시작해 완료를 기다리는 방식에 의존하지 마세요.

[다음: 화면 생명주기](https://github.com/dragonfavors/Stylet.MvvmToolkit/wiki/Screens)
