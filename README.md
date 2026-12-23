# FirstAppClean — Expo Sticker App

Учебное мобильное приложение на **Expo SDK 58 / React Native**, созданное по официальному туториалу Expo: [Create your first app](https://docs.expo.dev/tutorial/introduction/).

Приложение позволяет выбрать фото из галереи, наложить на него emoji-стикер, перемещать и масштабировать стикер жестами, а затем сохранить готовое изображение в медиатеку устройства.

## Возможности

- Выбор изображения из галереи через `expo-image-picker`.
- Отображение выбранного фото или стандартной картинки-заглушки.
- Выбор одного из шести emoji-стикеров в нативном `BottomSheet`.
- Перетаскивание стикера и изменение его размера двойным нажатием.
- Ограничение перемещения и масштаба в пределах области изображения.
- Сохранение результата в галерею с помощью `react-native-view-shot` и `expo-media-library`.
- Нативные элементы интерфейса для iOS и Android на базе `@expo/ui` (SwiftUI и Jetpack Compose).
- Навигация по вкладкам `Home` и `About` через `expo-router/native-tabs`.
- Отдельный экран `+not-found` для несуществующих маршрутов.

## Скриншоты

| Главный экран | Выбор фото | Выбор стикера |
|:---:|:---:|:---:|
| <img src="docs/screenshots/05-home-screen.jpg" width="240" alt="Главный экран"> | <img src="docs/screenshots/03-photo-picker.jpg" width="240" alt="Выбор фото из галереи"> | <img src="docs/screenshots/02-sticker-picker.jpg" width="240" alt="Выбор emoji-стикера"> |
| Стартовый экран с кнопками **Choose a photo** и **Use this photo** | Системный выбор изображения | Нижняя панель выбора стикера |

| Сохранение изображения | Экран About |
|:---:|:---:|
| <img src="docs/screenshots/01-saved-alert.jpg" width="240" alt="Сохранение изображения"> | <img src="docs/screenshots/04-about-screen.jpg" width="240" alt="Экран About"> |
| Диалог **Saved!** после сохранения | Вкладка **About** |

## Стек технологий

| Технология | Назначение |
| --- | --- |
| [Expo](https://docs.expo.dev/) `~58.1.5` | Платформа и инструменты разработки |
| [React Native](https://reactnative.dev/) `0.88.2` | Мобильный интерфейс |
| [React](https://react.dev/) `19.3.0` | UI-библиотека |
| [TypeScript](https://www.typescriptlang.org/) `~6.0.3` | Типизация |
| [Expo Router](https://docs.expo.dev/router/introduction/) `~58.1.2` | Файловая маршрутизация и вкладки |
| [expo-image](https://docs.expo.dev/versions/latest/sdk/image/) | Кэшируемое отображение изображений |
| [expo-image-picker](https://docs.expo.dev/versions/latest/sdk/imagepicker/) | Выбор фото из галереи |
| [expo-media-library](https://docs.expo.dev/versions/latest/sdk/media-library/) | Разрешения и сохранение в медиатеку |
| [react-native-view-shot](https://github.com/gre/react-native-view-shot) | Захват экрана/области в изображение |
| [expo-symbols](https://docs.expo.dev/versions/latest/sdk/symbols/) | Иконки SF Symbols / Material Symbols |
| [@expo/ui](https://docs.expo.dev/versions/latest/sdk/ui/) | Нативные SwiftUI и Jetpack Compose компоненты |
| [react-native-gesture-handler](https://docs.swmansion.com/react-native-gesture-handler/) `~3.3.0` | Жесты перетаскивания и нажатий |
| [react-native-reanimated](https://docs.swmansion.com/react-native-reanimated/) `4.7.1` | Анимации и shared values |
| [expo-splash-screen](https://docs.expo.dev/versions/latest/sdk/splash-screen/) | Splash-экран |

## Структура проекта

```text
FirstAppClean/
├── assets/
│   └── images/                  # Иконки, splash и emoji-стикеры
├── docs/
│   └── screenshots/             # Скриншоты приложения для документации
├── src/
│   ├── app/                     # Маршруты Expo Router
│   │   ├── _layout.tsx          # Корневой Stack + GestureHandlerRootView
│   │   ├── +not-found.tsx       # Экран 404
│   │   └── (tabs)/
│   │       ├── _layout.tsx      # Нижние вкладки Home / About
│   │       ├── index.tsx        # Главный экран
│   │       └── about.tsx        # Экран About
│   └── components/
│       ├── button*.tsx          # Кнопка: общая, Android (Compose), iOS (SwiftUI)
│       ├── circle-button*.tsx   # Круглая кнопка добавления стикера
│       ├── icon-button*.tsx     # Кнопки Reset / Save
│       ├── image-viewer.tsx     # Отображение выбранного изображения
│       ├── emoji-picker.tsx     # BottomSheet выбора стикера
│       ├── emoji-list.tsx       # Сетка emoji-стикеров
│       └── emoji-sticker.tsx    # Перетаскиваемый и масштабируемый стикер
├── app.json                     # Конфигурация Expo
├── package.json
└── tsconfig.json
```

## Запуск проекта

### Требования

- Node.js (рекомендуется LTS).
- npm.
- [Expo Go](https://expo.dev/go) на Android/iOS (версия, совместимая с SDK 58) или Android-эмулятор / iOS Simulator.

### Установка и запуск

```bash
cd FirstAppClean
npm install
npx expo start
```

После запуска откройте проект:

- на Android — сканированием QR-кода в Expo Go или нажатием `a`;
- на iOS — сканированием QR-кода в Expo Go или нажатием `i`;
- в браузере — нажатием `w`.

Если нужно сбросить кэш Metro после обновления зависимостей:

```bash
npx expo start --clear
```

## Скрипты

| Команда | Описание |
| --- | --- |
| `npm start` | Запуск dev-сервера Expo |
| `npm run android` | Запуск на Android |
| `npm run ios` | Запуск на iOS |
| `npm run web` | Запуск в браузере |
| `npx tsc --noEmit` | Проверка типов TypeScript |

## Как это работает

1. **Главный экран** (`src/app/(tabs)/index.tsx`) показывает `ImageViewer` с выбранным или стандартным изображением.
2. **Choose a photo** запрашивает доступ к галерее и открывает системный выбор через `expo-image-picker`.
3. **Use this photo** переводит экран в режим работы со стикером и открывает нижнюю панель выбора.
4. **EmojiPicker** показывает `BottomSheet` с сеткой из шести emoji-стикеров.
5. **EmojiSticker** использует `GestureDetector`, `usePanGesture` и `useTapGesture` из `react-native-gesture-handler`, а также `useSharedValue` и `useAnimatedStyle` из `react-native-reanimated` для перемещения и изменения размера.
6. **Save** захватывает область с изображением и стикером через `captureRef` и сохраняет результат в медиатеку через `Asset.create` из `expo-media-library`.
7. **Reset** возвращает главный экран к исходным кнопкам.

## Настройка

- В `app.json` заданы имя, slug, схема, иконки, splash-экран и плагины `expo-router` и `expo-image`. Пути к ассетам указывают на `assets/images/`.
- В `tsconfig.json` настроены алиасы:
  - `@/*` → `./src/*`
  - `@assets/*` → `./assets/*`
- Платформенные компоненты выбираются Metro автоматически по расширениям:
  - `*.android.tsx` — Jetpack Compose (`@expo/ui/jetpack-compose`);
  - `*.ios.tsx` — SwiftUI (`@expo/ui/swift-ui`);
  - `*.tsx` — общий вариант.

## Возможные проблемы

- **`Unable to resolve "@/components/..."`** — перезапустите Metro с очисткой кэша: `npx expo start --clear`.
- **`undefined is not a function` в `react-native-gesture-handler`** — версия библиотеки не совпадает с нативной версией в Expo Go. Установите совместимую версию:

  ```bash
  npx expo install react-native-gesture-handler
  ```

- **Ошибки версий зависимостей** — проверьте совместимость и исправьте версии:

  ```bash
  npx expo install --fix
  npx expo-doctor
  ```

## Материалы

- [Expo Tutorial](https://docs.expo.dev/tutorial/introduction/) — официальный туториал, по которому создавался проект.
- [Expo Documentation](https://docs.expo.dev/)
- [Expo Router Documentation](https://docs.expo.dev/router/introduction/)

## Лицензия

Проект распространяется по лицензии MIT (см. `LICENSE`). Изображения и emoji-ассеты — см. `assets/images/CREDITS.md`.
