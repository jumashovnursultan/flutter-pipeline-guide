# Flutter Build Pipeline - Полный гайд для Middle разработчика

## 🚀 Начало сборки

### 1. Написан код

### 2. `flutter build apk`

### 3. Flutter CLI запускается
- Читает `pubspec.yaml`
- Проверяет зависимости
- Определяет целевую платформу (android/ios/web)
- Выбирает режим сборки (debug/profile/release)

### 4. Dart Analyzer проверяет код
- Синтаксические ошибки
- Типы данных
- Неиспользуемые импорты
- Статический анализ
- Проверка null-safety

### 5. Если все ок → переход к компиляции

---

## 📦 Компиляция и упаковка

### 6. RELEASE MODE: Dart AOT Compiler компилирует в Native Machine Code
- Все `.dart` файлы
- Зависимости из `pubspec.yaml`
- Flutter framework код
- **Tree Shaking**: удаляет неиспользуемый код
- **Obfuscation**: запутывает имена классов/методов (если включен)
- Минификация кода

### 7. Компоненты упаковываются
- Flutter Engine (C++)
- Скомпилированный Dart код
- `flutter_assets/` (шрифты, изображения, AssetBundle)
- Манифест и Android-специфичные файлы

### 8. Android устанавливает APK
- Распаковывает в `/data/app/`
- Регистрирует в системе

---

## 🎬 Запуск приложения

### 9. Пользователь нажимает иконку

### 10. MainActivity загружается (FlutterActivity)

### 11. Flutter Engine инициализируется
- Skia Graphics Engine запускается
- Platform Channels создаются (связь Dart ↔ Native)

### 12. Dart VM/Runtime запускается
- **В Release**: AOT compiled код
- **В Debug**: JIT компиляция + Hot Reload поддержка

### 13. Dart Runtime загружает скомпилированный код в память

### 14. Dart инициализирует
- Глобальные переменные
- Статические поля
- Константы (`const` значения)

### 15. Dart ищет функцию `main()`

### 16. `main()` вызывается
```dart
void main() {
  runApp(MyApp());
}
```

### 17. `runApp(MyApp())` выполняется
- `WidgetsFlutterBinding.ensureInitialized()`
- Инициализирует `WidgetsBinding` (связь с Flutter Engine)
- Инициализирует `ServicesBinding` (platform channels)
- Инициализирует `SchedulerBinding` (frame callbacks)
- Инициализирует `GestureBinding` (обработка жестов)
- Инициализирует `RendererBinding` (render pipeline)

### 18. MyApp становится корневым виджетом
- `attachRootWidget(MyApp())` вызывается

---

## 🌳 WIDGET TREE CREATION

### 19. `MyApp.createElement()` вызывается
- Создаёт `StatelessElement` или `StatefulElement`
- Это первый Element в Element Tree

### 20. `rootElement.mount()` вызывается
- Элемент подключается к дереву
- Вызывает `build()` первый раз

### 21. `MyApp.build()` выполняется
```dart
Widget build(BuildContext context) {
  return MaterialApp(...);  // возвращает Widget
}
```
- **BuildContext = сам Element**
- Element реализует BuildContext

### 22. `MaterialApp.createElement()` создаёт свой Element
- `StatefulElement` для MaterialApp
- Создаёт State объект: `MaterialAppState`

### 23. `MaterialAppState.build()` вызывается
- Возвращает `WidgetsApp`
- `WidgetsApp` возвращает `Navigator`
- `Navigator` возвращает `Overlay`
- И так далее...

### 24. РЕКУРСИВНЫЙ ПРОЦЕСС для каждого виджета
1. `Widget.createElement()` → создаёт Element
2. `Element.mount()` → подключает к дереву
3. Element вызывает `build()` (если StatelessElement/StatefulElement)
4. `build()` возвращает новый Widget
5. Повторяем с шага 1 для дочерних виджетов

### 25. Widget Tree vs Element Tree

**Widget Tree (immutable):**
```
MyApp
└─ MaterialApp
   └─ Scaffold
      ├─ AppBar
      └─ Center
         └─ Text
```

**Element Tree (mutable, живёт долго):**
```
StatelessElement (MyApp)
└─ StatefulElement (MaterialApp)
   └─ StatefulElement (Scaffold)
      ├─ StatefulElement (AppBar)
      └─ StatelessElement (Center)
         └─ StatelessElement (Text)
```

### 26. Когда Element Tree построен
- Каждый Element имеет ссылку на Widget
- Каждый Element имеет ссылку на parent Element
- Каждый Element имеет ссылку на child Elements
- Element реализует BuildContext

---

## 🎨 RENDER TREE CREATION

### 27. Не все Element создают RenderObject!
- **ComponentElement** (StatelessElement, StatefulElement) → **НЕТ** RenderObject
- **RenderObjectElement** → **ДА**, создаёт RenderObject

**Примеры:**
- `Container` → RenderObjectElement → создаёт `RenderDecoratedBox`
- `Padding` → RenderObjectElement → создаёт `RenderPadding`
- `Text` → RenderObjectElement → создаёт `RenderParagraph`
- `Column` → RenderObjectElement → создаёт `RenderFlex`

### 28. `RenderObject.layout()` вызывается
- Parent передаёт Constraints дочерним
- **"Parent задаёт constraints, child выбирает size"**
- `BoxConstraints`: minWidth, maxWidth, minHeight, maxHeight

**Пример:**
```
Column (constraints: 0-400 width, 0-800 height)
  → Text (constraints: 0-400 width, 0-800 height)
     Text выбирает: width=200, height=50
  → Container (constraints: 0-400 width, 0-750 height)
     Container выбирает: width=400, height=100
```

### 29. `RenderObject.paint()` вызывается
- Каждый RenderObject рисует себя на Canvas
- Canvas → Skia команды (drawRect, drawCircle, etc)
- Создаётся Layer Tree для композитинга

### 30. LAYER TREE создаётся
- `TransformLayer` (для Transform виджетов)
- `OpacityLayer` (для Opacity виджетов)
- `ClipRectLayer` (для ClipRect виджетов)
- Это позволяет GPU эффективно композитить

### 31. Compositing происходит
- Layer Tree → Scene
- Scene отправляется в Flutter Engine

### 32. Rasterization (Flutter Engine + Skia)
- Skia превращает команды в пиксели
- GPU рендерит финальную картинку
- Использует OpenGL/Vulkan/Metal

### 33. Frame отправляется на экран
- 60 FPS = каждые ~16.67ms новый frame
- VSync синхронизирует с частотой экрана

### 34. **Вы видите UI! 🎉**

---

## 🔥 HOT RELOAD МЕХАНИЗМ (Debug Mode)

### 35. Вы меняете код и нажимаете Hot Reload (Ctrl+S)

### 36. Dart VM получает измененный код
- Только измененные файлы
- **НЕ** перезапускает приложение
- **НЕ** сбрасывает State

### 37. Dart VM делает
- Загружает новый код в изолят
- Заменяет старые классы новыми
- Сохраняет State объекты (!)

### 38. Flutter Framework делает
- Вызывает `reassemble()` для всех Element
- Element помечаются как dirty
- `build()` вызывается заново
- Widget Tree пересобирается

### 39. Reconciliation (Widget → Element)
- Старый Widget vs Новый Widget
- Если `widget.runtimeType == newWidget.runtimeType && widget.key == newWidget.key`
  - Element переиспользуется
  - `element.update(newWidget)` вызывается
- Иначе:
  - Старый Element `unmount()`
  - Новый Element создаётся

### 40. Keys играют критичную роль

**БЕЗ key: сравнение по позиции**
```dart
List<Widget> items = [Widget1(), Widget2(), Widget3()];
// Удаляем Widget1
items = [Widget2(), Widget3()];
// Flutter думает: Widget1 → Widget2 (обновить), 
// Widget2 → Widget3 (обновить), Widget3 удалить
```

**С key: сравнение по key**
```dart
List<Widget> items = [
  Widget1(key: ValueKey(1)),
  Widget2(key: ValueKey(2)),
  Widget3(key: ValueKey(3))
];
// Удаляем Widget1
items = [Widget2(key: ValueKey(2)), Widget3(key: ValueKey(3))];
// Flutter видит: Widget1 удалить, Widget2 и Widget3 остаются
```

---

## ⚡ OPTIMIZATION & CONST

### 41. const виджеты КРИТИЧЕСКИ важны

**БЕЗ const** - создаётся новый Widget при каждом `build()`
```dart
Widget build(BuildContext context) {
  return Text('Hello');  // Новый объект каждый раз!
}
```

**С const** - создаётся ОДИН раз
```dart
Widget build(BuildContext context) {
  return const Text('Hello');  // Переиспользуется!
}
```

### 42. Flutter пропускает rebuild для const виджетов
- Если `Widget == newWidget` (ссылка на тот же объект)
- Element не вызывает `build()`
- **Огромная оптимизация!**

---

## 🔗 INHERITEDWIDGET & BUILDCONTEXT

### 43. BuildContext - это Element
```dart
Widget build(BuildContext context) {
  // context === this Element
}
```

### 44. `context.dependOnInheritedWidgetOfExactType<T>()`
- Идёт вверх по Element Tree
- Ищет ближайший InheritedElement типа T
- Регистрирует зависимость (!)
- Когда InheritedWidget обновляется → зависимые Elements rebuild

### 45. Пример InheritedWidget (Provider, Theme)
```dart
Theme.of(context)  // ищет InheritedWidget вверх по дереву
MediaQuery.of(context)
Navigator.of(context)
```

---

## 📱 PLATFORM CHANNELS (Dart ↔ Native)

### 46. MethodChannel для вызова native кода
```dart
const platform = MethodChannel('com.example.app/battery');
final batteryLevel = await platform.invokeMethod('getBatteryLevel');
```

### 47. Flutter Engine передаёт вызов
```
Dart → MethodChannel → Platform Channel → Native (Kotlin/Swift)
Native код выполняется → Возвращает результат → Dart получает
```

### 48. EventChannel для стримов событий
- GPS координаты
- Сенсоры
- Уведомления

---

## 🧵 ISOLATES & ASYNC

### 49. Dart - single-threaded, но есть Isolates
- Главный Isolate (UI thread)
- Дополнительные Isolates (background work)

### 50. `Isolate.spawn()` создаёт новый изолят
- Отдельная память (**NO shared memory!**)
- Общение через SendPort/ReceivePort
- Полезно для тяжёлых вычислений

### 51. async/await работает без блокировки
- Event Loop обрабатывает Future
- Не блокирует UI thread
- Используйте для I/O операций

---

## 🏗️ RELEASE vs DEBUG MODE

### 52. DEBUG MODE
✅ JIT компиляция  
✅ Hot Reload работает  
✅ Assertions включены (assert)  
✅ Debugging information  
❌ Медленнее в ~10 раз  
❌ Больший размер  

### 53. RELEASE MODE
✅ AOT компиляция в native код  
✅ Tree shaking (удаление мёртвого кода)  
✅ Обфускация  
✅ Оптимизации  
❌ НЕТ Hot Reload  
❌ НЕТ debugging  

### 54. Размер APK оптимизируется
```bash
flutter build apk --split-per-abi
```
- Создаёт отдельные APK для arm64-v8a, armeabi-v7a, x86_64
- Меньший размер для каждой архитектуры

### 55. **Вы получаете быстрое, нативное приложение! 🚀**

---

## 📚 Ключевые концепции для Middle разработчика

### Must Know:
- ✅ Три дерева: Widget → Element → Render
- ✅ Hot Reload механизм и reconciliation
- ✅ Keys и их типы (ValueKey, ObjectKey, GlobalKey)
- ✅ const оптимизации
- ✅ InheritedWidget и BuildContext
- ✅ Platform Channels для native кода
- ✅ Isolates для тяжёлых вычислений
- ✅ Разница между Debug и Release сборками
- ✅ Tree shaking и оптимизация bundle size

### Bonus Points:
- 🎯 Layout constraints ("constraints go down, sizes go up")
- 🎯 Когда создаётся RenderObject, а когда нет
- 🎯 Layer Tree и compositing
- 🎯 VSync и frame rendering pipeline
- 🎯 Event Loop и async/await механизм
