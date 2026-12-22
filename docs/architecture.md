# Архитектура VkEducation

Проект написан на Kotlin с Jetpack Compose, Hilt, Retrofit и Room. Основные исходники находятся в `app/src/main/java/io/mmaltsev/vkeducation/`.

## Структура

- `presentation`: экраны Compose, ViewModel, состояния и события пользовательского интерфейса.
- `domain`: модели, интерфейсы репозиториев и use case.
- `data`: Retrofit API, DTO, Room DAO и Entity, мапперы и реализации репозиториев.
- `di`: создание и предоставление зависимостей через Hilt.

## Загрузка данных карточки

1. [MainActivity](../app/src/main/java/io/mmaltsev/vkeducation/presentation/MainActivity.kt) открывает [AppDetailsScreen](../app/src/main/java/io/mmaltsev/vkeducation/presentation/appdetails/AppDetailsScreen.kt).
2. Экран получает [AppDetailsViewModel](../app/src/main/java/io/mmaltsev/vkeducation/presentation/appdetails/AppDetailsVIewModel.kt) через `hiltViewModel()`.
3. ViewModel вызывает [GetAppDetailsUseCase](../app/src/main/java/io/mmaltsev/vkeducation/domain/appdetails/GetAppUseCase.kt), который обращается к [AppDetailsRepository](../app/src/main/java/io/mmaltsev/vkeducation/domain/appdetails/AppDetailsRepository.kt).
4. [AppDetailsRepositoryImpl](../app/src/main/java/io/mmaltsev/vkeducation/data/appdetails/AppDetailsRepositoryImpl.kt) получает данные из [AppDetailsDao](../app/src/main/java/io/mmaltsev/vkeducation/data/appdetails/local/AppDetailsDao.kt). Если записи нет, используется [AppApi](../app/src/main/java/io/mmaltsev/vkeducation/data/appdetails/AppApi.kt), после чего данные преобразуются и сохраняются в Room.
5. Преобразования выполняют [AppDetailsMapper](../app/src/main/java/io/mmaltsev/vkeducation/data/appdetails/AppDetailsMapper.kt) и [AppDetailsEntityMapper](../app/src/main/java/io/mmaltsev/vkeducation/data/appdetails/local/AppDetailsEntityMapper.kt). Модель карточки описана в [AppDetails](../app/src/main/java/io/mmaltsev/vkeducation/domain/appdetails/AppDetails.kt).

## Обновление интерфейса

DAO возвращает `Flow`, на который подписывается репозиторий. ViewModel получает значения из потока и обновляет `MutableStateFlow<AppDetailsState>`. В [AppDetailsScreen](../app/src/main/java/io/mmaltsev/vkeducation/presentation/appdetails/AppDetailsScreen.kt) состояние наблюдается через `collectAsState()`.

Когда значение StateFlow меняется, Compose обновляет экран. В зависимости от состояния показывается загрузка, ошибка или [AppDetailsContent](../app/src/main/java/io/mmaltsev/vkeducation/presentation/appdetails/AppDetailsContent.kt). Для одноразовых событий ViewModel использует `Channel`.

## Внедрение зависимостей

[AppDetailsViewModel](../app/src/main/java/io/mmaltsev/vkeducation/presentation/appdetails/AppDetailsVIewModel.kt) помечена `@HiltViewModel`, а её конструктор использует `@Inject`. Через конструктор она получает `GetAppDetailsUseCase` и `GetSimilarAppsUseCase`. Зависимости предоставляются в [AppModule](../app/src/main/java/io/mmaltsev/vkeducation/di/AppModule.kt). Класс [App](../app/src/main/java/io/mmaltsev/vkeducation/App.kt) отмечен `@HiltAndroidApp`.

## Скриншоты

Список URL предусмотрен в [AppDetails](../app/src/main/java/io/mmaltsev/vkeducation/domain/appdetails/AppDetails.kt) как `screenshotUrlList`. Для горизонтального отображения используется [ScreenshotsList](../app/src/main/java/io/mmaltsev/vkeducation/presentation/appdetails/ScreenshotsList.kt) с `HorizontalPager` и `AsyncImage` из Coil. Компонент вызывается из [AppDetailsContent](../app/src/main/java/io/mmaltsev/vkeducation/presentation/appdetails/AppDetailsContent.kt).

Требования к полноэкранному просмотру находятся в [specs/screenshot-viewer.md](../specs/screenshot-viewer.md).
