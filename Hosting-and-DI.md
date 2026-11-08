# 호스트와 DI

[문서 홈](https://github.com/dragonfavors/Stylet.MvvmToolkit/wiki)

Generic Host가 설정·서비스 시작·종료를 관리하고 Microsoft DI가 객체를 생성합니다. 공통 코어에는 호스트나 DI 컨테이너가 없습니다.

## 서비스 등록

[빠른 시작](https://github.com/dragonfavors/Stylet.MvvmToolkit/wiki/Quick-Start)의 Bootstrapper에 필요한 등록을 추가합니다.

```csharp
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.Hosting;

namespace DemoApp;

public class Bootstrapper : Stylet.Bootstrapper<ShellViewModel>
{
    protected override void ConfigureHost(HostApplicationBuilder builder)
    {
        // 설정·로깅·호스트 옵션
    }

    protected override void ConfigureServices(IServiceCollection services)
    {
        // services.AddSingleton<IDataService, DataService>();
    }
}
```

앱 등록 후 빠진 기본 서비스를 TryAdd로 채웁니다. 같은 타입을 앱이 등록하면 그 등록을 사용합니다.

| 기본 서비스 | 수명 |
|---|---|
| Bootstrapper의 루트 VM | Singleton |
| ViewManager / IViewManager / IWindowManager | Singleton |
| IMessenger | Singleton. 기본값은 WeakReferenceMessenger.Default |
| IMessageBoxViewModel | Transient |

필요한 서비스는 생성자로 받습니다. 미등록 View는 ActivatorUtilities로 만들 수 있지만 그 생성자 의존성까지 자동 등록하지는 않습니다. 창·탭별 Scope도 자동 생성하지 않습니다.

기본 `IMessenger` 등록은 Screen의 기본 활성 메신저와 같은 인스턴스입니다. 앱이 등록한 구현이 있으면 유지합니다. 사용자 지정 전달자를 쓰는 Screen 직접 상속 VM은 주입받은 값을 `base(validator, messenger)`로 넘겨야 하며, DI 등록만으로 기존 VM의 메신저가 바뀌지는 않습니다. LongMessenger·AlwaysMessenger는 별도의 공유 인스턴스를 유지합니다. [메시징](https://github.com/dragonfavors/Stylet.MvvmToolkit/wiki/Messaging)

## 시작과 종료

```text
시작: 호스트 구성 → Hosted Service.StartAsync → 루트 VM 활성화 → 창 표시
정상 종료: 창 종료 확인·정리 → Hosted Service.StopAsync → 호스트 폐기 → WPF 종료
```

| 진입 방식 | 시작 | 앱 종료 |
|---|---|---|
| Bootstrapper | ApplicationLoader가 StartAsync 호출 | ShutdownAsync |
| 앱이 만든 호스트 | StartStyletAsync(host) | ShutdownStyletAsync |

종료가 거절되면 창과 호스트를 유지합니다. `StopAsync`·`DisposeAsync`는 호스트 정리용이며 창 닫기 API는 아닙니다. 정상 UI 종료에는 위 표의 앱 종료 API를 사용합니다.

기존 OnLastWindowClose·OnMainWindowClose 정책을 따르되 정리를 기다리는 동안 내부적으로 OnExplicitShutdown을 사용합니다. 원래 OnExplicitShutdown이면 앱이 종료를 요청해야 합니다. Application.Shutdown 직접 호출이나 OnExit의 새 async void 작업에 비동기 정리를 맡기지 않습니다.

## 누가 Dispose하는가

| 생성 방식 | 폐기 책임 |
|---|---|
| DI가 타입·등록 팩터리로 생성 | 해당 컨테이너 또는 Scope |
| AddSingleton(instance)로 전달 | 객체를 만든 호출자 |
| 앱이 new / ActivatorUtilities로 생성 | 호출자 또는 화면 소유자 |

Conductor의 `DisposeChildren` 기본값은 true입니다. DI 소유 VM을 자식으로 넣으면 false로 설정하고 DI Scope에서 정리해 중복 폐기를 피합니다. 이 설정이 Scope까지 만들거나 해제하지는 않습니다.

대화상자 호출 메서드에서 Scope를 소유하는 예입니다. EditorViewModel은 해당 Scope에서 조회할 수 있도록 등록해야 합니다.

```csharp
await using var scope = services.CreateAsyncScope();
var editor = scope.ServiceProvider.GetRequiredService<EditorViewModel>();
bool? accepted = await windows.ShowDialogAsync(editor);
// 메서드를 벗어나면 Scope가 VM과 종속 서비스를 정리합니다.
```

`services`는 IServiceProvider, `windows`는 IWindowManager입니다. VM의 Scope가 기본 ViewFactory에 자동 전달되는 것은 아닙니다.

## 설정 파일

기본 Bootstrapper는 실행 파일 디렉터리를 설정 기준 경로로 사용합니다. 앱 프로젝트에 다음을 추가하면 appsettings.json을 출력 폴더로 복사합니다.

```xml
<ItemGroup>
    <None Update="appsettings.json" CopyToOutputDirectory="PreserveNewest" />
</ItemGroup>
```

직접 Main을 구성할 때는 앱이 설정 경로를 정합니다. [커스텀 Main](https://github.com/dragonfavors/Stylet.MvvmToolkit/wiki/Custom-Main)
