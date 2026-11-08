# 비동기 화면 전환과 탭

[문서 목차](https://github.com/dragonfavors/Stylet.MvvmToolkit/wiki)

Conductor는 자식의 활성화·비활성화·종료·폐기를 기다립니다. `ActiveItem`과 컬렉션 `Items`는 읽기 전용이며 변경은 비동기 메서드로 요청합니다.

| 종류 | 화면 전환 동작 |
|---|---|
| `Conductor<T>` | 이전 화면의 종료 허용 여부 확인 → 종료·폐기 → 새 화면 활성화 |
| `Collection.OneActive` | 이전 화면을 비활성화해 보관 → 새 화면 활성화 |
| `Collection.AllActive` | 등록한 자식을 함께 활성화 |
| `StackNavigation` | 이전 화면을 이력에 보관하고 `GoBackAsync()`로 복귀 |

부모가 아직 비활성 상태이면 자식 등록·선택만 준비합니다. 부모 활성화가 자식 활성화 완료를 기다립니다. 부모를 닫으면 소유한 자식의 종료·폐기 완료도 기다립니다.

## 단일 화면

```csharp
using CommunityToolkit.Mvvm.Input;
using Stylet;
using System.Threading;
using System.Threading.Tasks;

public class HomeViewModel : Screen { }
public class SettingsViewModel : Screen { }

public partial class ShellViewModel : Conductor<IScreen>
{
    protected override Task OnInitialActivatedAsync(CancellationToken token) =>
        this.ActivateItemAsync(new HomeViewModel());

    [RelayCommand]
    private async Task OpenSettingsAsync()
    {
        bool changed = await this.ActivateItemAsync(new SettingsViewModel());
        // changed == false이면 이전 화면이 종료를 거절했습니다.
    }
}
```

`ActivateItemAsync`가 성공한 뒤 `ActiveItem`을 갱신합니다. 교체 전에 이전 화면을 닫는 종류에서는 새 화면의 로딩이 실패해도 이미 종료한 화면을 되살리지는 않습니다. 보관하는 종류는 가능한 경우 이전 화면을 다시 활성화합니다. 실패한 새 자식도 소유 목록에 남아 재시도하거나 명시적으로 닫을 수 있습니다.

## 탭

```csharp
public class TabsViewModel : Conductor<IScreen>.Collection.OneActive
{
    protected override async Task OnInitialActivatedAsync(CancellationToken token)
    {
        var home = new HomeViewModel();
        await this.AddItemAsync(home);
        await this.AddItemAsync(new SettingsViewModel());
        await this.ActivateItemAsync(home);
    }
}
```

```xml
<TabControl Style="{StaticResource StyletConductorTabControl}" />
```

기본 스타일은 `Items`를 표시하고 `ActiveItem`을 단방향 바인딩합니다. `ConductorSelection`이 선택 변경을 `ActivateItemAsync`로 전달하고 대기 중 선택 UI를 비활성화합니다. 실패하면 이전 선택을 복구합니다. 직접 스타일을 만들 때도 이 연결을 사용하거나 앱의 비동기 선택 명령으로 처리하세요.

## 추가·닫기·이력 정리

- OneActive는 `await AddItemAsync(item)`으로 선택 없이 추가할 수 있습니다. `ActivateItemAsync(item)`은 없는 자식도 추가합니다.
- AllActive는 `ActivateItemAsync(item)`으로 등록하고 부모가 활성 상태이면 즉시 활성화까지 기다립니다.
- `CloseItemAsync(item)` 또는 자식의 `RequestCloseAsync()`는 종료 조건을 확인합니다. 허용되면 진행 중인 활성화를 취소하고 종료·폐기를 기다립니다.
- OneActive·AllActive의 `ClearAsync()`는 전체 종료 허용 여부를 확인한 뒤 모두 닫습니다.
- StackNavigation의 `GoBackAsync()`는 현재 화면을 닫고 이전 화면을 활성화합니다. `ClearAsync()`는 현재 화면을 남기고 이전 이력을 종료 조건 확인 후 정리합니다.
- `DisposeChildren`은 기본 true입니다. DI가 소유한 객체를 별도로 폐기하면 안 되는 구성에서는 소유권에 맞춰 false를 사용합니다.

한 자식은 한 부모가 소유합니다. 다른 부모가 연결된 화면으로 전환하면 예외가 발생합니다. 같은 Conductor 안의 탐색은 순서대로 처리하며, 자식 활성화 훅 안에서 부모 탐색을 기다리는 재진입은 허용하지 않습니다.

[화면 생명주기](https://github.com/dragonfavors/Stylet.MvvmToolkit/wiki/Screens) · [호스트와 DI](https://github.com/dragonfavors/Stylet.MvvmToolkit/wiki/Hosting-and-DI)
