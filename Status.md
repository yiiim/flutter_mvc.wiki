
# Mvc的状态管理

在Mvc中，状态的类型为```MvcStateValue<T>```

```dart
class MvcStateValue<T> extends ChangeNotifier {
  MvcStateValue(this.value);
  T value;

  void update() => notifyListeners();
}
```

它是一个类似于```ValueNotifier```的类，不过并不会在每次setValue的发送通知，仅会在调用```update()```方法时发送。这里可以理解为**每次```update()```时触发状态更新**。

## 使用状态更新Widget

```MvcStateScope```可以配合```MvcStateValue<T>```更新```Widget```，它的定义如下所示：

```dart
class MvcStateScope<TControllerType extends MvcController> extends Widget {
  const MvcStateScope(this.builder, {this.stateProvider, this.child, Key? key}) : super(key: key);

  final Widget Function(MvcWidgetStateProvider state) builder;

  final MvcStateProvider? stateProvider;

  final Widget? child;
}
```

**builder**状态更新时重建的builder

**stateProvider**状态提供者，通常为```MvcController```，如果为空，则状态提供者为离```MvcStateScope```最近的类型为泛型```TControllerType```的```MvcController```

**child**在状态更新时，如果有不需要更新的Widget，通过这个参数传递，可以通过```builder```方法中的参数获取

使用方式：

```dart
MvcStateScope<IndexPageController>(
    (MvcWidgetStateProvider state) {
        return Text("${state.get<int>()}");
    },
)
```

在builder方法中的参数```MvcWidgetStateProvider```可以**获取状态提供者提供的全部状态**，并且一旦**通过它获取过的状态更新时，Widget就会更新**。

状态提供者```MvcStateProvider```的定义如下：

```dart
abstract class MvcStateProvider {
  T? getState<T>({Object? key});

  MvcStateValue<T>? getStateValue<T>({Object? key});
}
```

它是一个抽象接口，尽管你可以自己实现它为```MvcStateScope```提供状态，但是在Mvc中状态提供者通常为```MvcController```。所有状态相关的操作均在```MvcController```中进行。

## 初始化状态

```dart
MvcStateValue<T> initState<T>(T state, {Object? key, MvcStateAccessibility accessibility = MvcStateAccessibility.public})
```

在Controller中初始化状态，任何时候都可以使用```initState```来初始化一个新的状态，状态将会保存在Controller中直至Controller销毁。

**key**，状态标识，**在同一个Controller中状态依靠泛型类型以及```key```的hashCode来区分唯一性**

**accessibility**，状态的访问级别：

```dart
enum MvcStateAccessibility {
  /// 全局的
  global,

  /// 公开的
  public,

  /// 私有的
  private,

  /// 内部的
  internal,
}
```

* global，任何Controller都可以获取到该状态
* public，当前Controller以及他的子级可以获取到该状态，默认为public
* private，当前Controller以及的ControllerPart可以获取到该状态
* internal，只有状态创建者才可以获取该状态

## 获取状态

可以在Controller中获取状态，或者在UI中使用```MvcStateScope```时在builder方法中获取状态，在Controller中获取状态的方法为：

```dart
T? getState<T>({Object? key, bool onlySelf = false});
```

获取状态时，**根据初始化状态时的Key和状态类型来查找状态**。查找状态不仅会查找当前Controller初始化的状态，还会依次查找父级中访问级别为```public```以上的状态，如果查找到最顶级还没有找到，则会查找当前所有Controller中访问级别为```global```的状态

如果状态不存在则会返回null，但是如果状态本身为null，你可以使用```getStateValue```方法来获取返回的```MvcStateValue```，如果```MvcStateValue```为null则表示没有获取到改状态，如果```MvcStateValue```不为null，则它的value属性就是状态值

### 从MvcStateScope获取状态

```dart
MvcStateScope<IndexPageController>(
    (MvcWidgetStateProvider state) {
        return Text("${state.get<int>()}");
    },
)
```

在使用```MvcStateScope```获取状态时，默认从离```MvcStateScope```最近的类型为```MvcStateScope```所指定的泛型类型的Controller获取。也指定参数```stateProvider```从指定的Controller获取。

## 更新状态

```dart
MvcStateValue<T>? updateState<T>({void Function(MvcStateValue<T> state)? updater, Object? key})
```

**updater**在改方法中可以将状态设置为新的值，不过即使不设置，也会触发状态更新

**key**和获取状态一样，需要更新的状态的标识

同样需要在Controller中调用，如果没有获取到要更新的状态则返回null，仅可更新自己创建的状态。

## 删除状态

```dart
void deleteState<T>({Object? key});
```

同样在Controller中调用，仅可删除自己创建的状态。

## Part

在使用Key和类型作为状态的唯一标识时，可能需要创建很多的Key，造成代码的混乱不堪，为了减轻这种状况可以为状态创建一个Part，可以前往此处阅读详细的关于Part的文档

## Model状态

在Controller中可以直接使用model属性获取Model，Model也是一个状态，也可以使用获取状态的方式获取（key为null），当Controller所属的Mvc被外部重建时Model状态将会更新

## 状态总结

Controller主要职责就是处理逻辑，管理状态。

在Controller中无需处理UI相关的事情，只需要管理好状态，然后交由UI使用，同时UI只需获取状态然后根据状态展示UI，UI甚至都不需要知道状态是由谁提供的。状态的可访问级别可以让Controller中的状态可以被更多的想要获取的UI组件获取。Controller无需理会谁会获取状态，只需要管理谁可以获取状态即可。

### Model

在Controller中可以直接使用model属性获取Model，Model也是一个状态，也可以使用获取状态的方式获取（key为null），当Controller所属的Mvc被外部重建时Model状态将会更新

### MvcControllerPart

当Controller中逻辑较多时，可以将一些独立的逻辑移入```Part```，在Controller中注册```Part```：

```dart
void registerPart<TPartType extends MvcControllerPart>(TPartType part);
```

每个```Part```中都有自己的状态，在```Part```中使用状态和Controller类似，并且```Part```中的状态和它的Controller中的状态并不冲突，他们可以初始化同样类型同样key的状态，```Part```中除了访问级别为internal外的状态都可以被Controller获取。

但是在Controller中获取时，将会优先获取Controller自己的状态，如果需要优先获取Part中的状态，则可以先获取```Part```，然后使用```Part```获取状态，在Controller中获取Part的方式为：

```dart
TPartType? part<TPartType extends MvcControllerPart>({bool tryGetFromParent = true})
```

**tryGetFromParent**表示是否获取父级Controller的Part

### 获取其他Controller


## MvcStateScope

```MvcStateScope```依靠```InheritedWidget```获取最近的指定类型的Controller，如果没有指定类型，则获取最近的```MvcController```，```builder```方法中的参数获取状态即从该Controller获取

## MvcProxy

 可以使用```MvcProxyController```来作为一个只有逻辑没有UI的Controller，使用方式为：

```dart
MvcProxy(
  proxyCreate: () => Controller(),
  child: ...,
)
```

如果有很多个这样的Controller

```dart
MvcMultiProxy(
    proxyCreate: [
      () => Controller1(),
      () => Controller2(),
    ],
    child: ...,
),
```

即使没有UI，MvcProxyController同样是树中的一个节点

## View

MvcView的原型为

```dart
abstract class MvcView<TControllerType extends MvcController<TModelType>, TModelType> {
  Widget buildView(MvcContext<TControllerType, TModelType> ctx);
}
```

参数```MvcContext```中可以获取强类型的Controller和Model

---

## 完整样例

```dart
import 'package:flutter/material.dart';
import 'package:flutter_mvc/flutter_mvc.dart';

void main() {
  runApp(const MyApp());
}

class MyApp extends StatelessWidget {
  const MyApp({Key? key}) : super(key: key);

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      theme: ThemeData(
        primarySwatch: Colors.blue,
      ),
      home: Mvc<IndexPageController, IndexPageModel>(
        create: () => IndexPageController(),
        model: IndexPageModel(title: "Flutter Demo"),
      ),
    );
  }
}

/// Model
class IndexPageModel {
  IndexPageModel({required this.title});
  final String title;
}

/// View
class IndexPage extends MvcView<IndexPageController, IndexPageModel> {
  @override
  Widget buildView(ctx) {
    return Scaffold(
      appBar: AppBar(
        title: Text(ctx.model.title),
      ),
      body: Center(
        child: Column(
          mainAxisAlignment: MainAxisAlignment.center,
          children: <Widget>[
            const Text(
              'You have pushed the button this many times:',
            ),
            MvcStateScope<IndexPageController>(
              (state) {
                return Text("${state.get<int>()}");
              },
            ),
          ],
        ),
      ),
      floatingActionButton: FloatingActionButton(
        onPressed: ctx.controller.incrementCounter,
        tooltip: 'Increment',
        child: const Icon(Icons.add),
      ),
    );
  }
}

/// Controller
class IndexPageController extends MvcController<IndexPageModel> {
  @override
  void init() {
    super.init();
    initState<int>(0); // 初始化状态
  }

  void incrementCounter() {
    updateState<int>(updater: ((state) => state?.value++)); // 更新状态
  }

  @override
  MvcView view(model) {
    return IndexPage();
  }
}
```
