<p align="center">
  <img src="./assets/musicenter.svg" width="100%" alt="MusiCenter — плеер SoundCloud для Windows">
</p>

<p align="center">
  <strong>Персональное радио, караоке и ваша коллекция SoundCloud в одном окне.</strong>
</p>

<p align="center">
  <a href="https://github.com/st1cklett/MusiCenter_SoundCloud_Deskstop/releases/download/3.0.9/MusiCenter-3.0.9.exe"><img src="./assets/windows.svg" width="294" alt="Скачать MusiCenter 3.0.9 для Windows x64"></a>
</p>

<p align="center">
  <a href="https://github.com/st1cklett/MusiCenter_SoundCloud_Deskstop/releases/tag/3.0.9"><strong>Что нового в 3.0.9</strong></a> &nbsp;·&nbsp;
  <a href="https://github.com/st1cklett/MusiCenter_SoundCloud_Deskstop/releases/download/3.0.9/MusiCenter-3.0.9.zip"><strong>Исходники на Rust</strong></a> &nbsp;·&nbsp;
  <a href="#keys"><strong>Горячие клавиши</strong></a>
</p>

[![СаундВолна и DayList на главной странице MusiCenter с живыми обоями «Послесвечение»](./assets/soundwave.gif)](./assets/full/soundwave.gif?raw=true)

<a name="guide"></a>
<p align="center">
  <a href="#radio"><strong>СаундВолна</strong></a> &nbsp; &nbsp;
  <a href="#track"><strong>Аудиограмма</strong></a> &nbsp; &nbsp;
  <a href="#queue"><strong>Очередь</strong></a> &nbsp; &nbsp;
  <a href="#karaoke"><strong>Караоке</strong></a> &nbsp; &nbsp;
  <a href="#island"><strong>Dynamic Island</strong></a><br>
  <a href="#sound"><strong>Звук</strong></a> &nbsp; &nbsp;
  <a href="#themes"><strong>Живые темы</strong></a> &nbsp; &nbsp;
  <a href="#library"><strong>Библиотека</strong></a> &nbsp; &nbsp;
  <a href="#keys"><strong>Клавиши</strong></a> &nbsp; &nbsp;
  <a href="#install"><strong>Установка</strong></a>
</p>

<p align="center"><sub>Нажмите на GIF, чтобы открыть её в Full&nbsp;HD.</sub></p>

<a name="radio"></a>

## <img src="./assets/icons/radio.svg" width="30" align="middle" alt=""> &nbsp;СаундВолна и DayList

**СаундВолна** — персональное радио на главной странице. Нажмите на волну, чтобы начать слушать. Лайки, история прослушиваний и отметки «Не нравится» влияют на следующие подборки.

В меню **«Настроить волну»** задайте настроение и выберите, что хочется услышать.

- **Любимое** — вернуться к знакомым песням.
- **Незнакомое** — открыть для себя новых исполнителей.
- **Популярное** — послушать то, что сейчас выбирают другие.

**DayList** собирает плейлист под время суток. На карточке с виниловой пластинкой видно, когда обновится подборка. Нажмите «Слушать», чтобы запустить её прямо с главной.

<a name="track"></a>

## <img src="./assets/icons/track.svg" width="30" align="middle" alt=""> &nbsp;Аудиограмма трека

Нажмите на название песни в «Любимых треках». В карточке откроются обложка, пластинка и **аудиограмма**. Оранжевым отмечена прослушанная часть песни. Наведите курсор на волну, чтобы увидеть время, и нажмите на нужный момент.

[![Трек «что тебя гложет» от k0vertessence. Переход из библиотеки в карточку и перемотка по аудиограмме](./assets/waveform.gif)](./assets/full/waveform.gif?raw=true)

**Комментарии с отметкой времени** помогают найти момент, который обсуждают другие слушатели. Нажмите на отметку у комментария, чтобы перейти к этому фрагменту. Если SoundCloud не прислал аудиограмму, для перемотки остаётся обычная шкала.

<a name="queue"></a>

## <img src="./assets/icons/queue.svg" width="30" align="middle" alt=""> &nbsp;Поиск и очередь

Помните строчку из припева, но забыли название? Откройте **Поиск → По тексту**, введите фразу и нажмите <kbd>Enter</kbd>. Если знаете исполнителя, выберите «Треки и артисты».

Нашли подходящую песню? Выберите **«Играть следующим»** в меню трека. Текущая песня доиграет до конца.

[![Во время воспроизведения fell asleep трек «ИСКУССТВЕННЫЙ КОНТРОЛЬ» перемещается на первое место в очереди](./assets/queue.gif)](./assets/full/queue.gif?raw=true)

Нажмите <kbd>Q</kbd>, чтобы открыть очередь. Перетащите трек за точки слева или перейдите к ним клавишей <kbd>Tab</kbd> и используйте стрелки. <kbd>Home</kbd> отправит песню в начало списка, <kbd>End</kbd> — в конец.

<a name="karaoke"></a>

## <img src="./assets/icons/karaoke.svg" width="30" align="middle" alt=""> &nbsp;Построчное караоке

Откройте текст в плеере. Текущая строка выделяется целиком, а следующая уже видна под ней. Нажмите на строку, чтобы вернуться к началу фразы и спеть её ещё раз.

[![Построчное караоке на примере «что тебя гложет» — k0vertessence. Живые обои «Орбита»](./assets/karaoke.gif)](./assets/full/karaoke.gif?raw=true)

Если слова идут раньше музыки или запаздывают, попробуйте другую версию синхронизации. Переключатель **LRCLIB / Musixmatch** появляется, когда оба источника прислали текст с таймкодами.

<a name="island"></a>

## <img src="./assets/icons/island.svg" width="30" align="middle" alt=""> &nbsp;Dynamic Island

Нажмите значок между очередью и эквалайзером. Главное окно свернётся, а поверх других окон останется компактная панель с обложкой и названием трека. При наведении откроются кнопки управления и **караоке**, если для песни есть синхронизированный текст.

[![Dynamic Island на фоне «Шёлк» — переключение с FORTUNA 812-Black Water на «что тебя гложет» и построчное караоке](./assets/dynamic-island.gif)](./assets/full/dynamic-island.gif?raw=true)

- **Переместить панель** — потяните за обложку или название. Позиция сохранится.
- **Изменить громкость** — прокрутите колесо мыши над панелью.
- **Вернуться в MusiCenter** — нажмите на панель правой кнопкой мыши.

В **Настройках → Dynamic Island** можно выбрать расположение и лимит кадров, отключить караоке при наведении или анимацию свёрнутой панели.

<a name="sound"></a>

## <img src="./assets/icons/sound.svg" width="30" align="middle" alt=""> &nbsp;Настройка звука

Попробуйте пресет **«Вокал»**, чтобы выделить голос, или **«Бас+»**, чтобы усилить низкие частоты. В эквалайзере десять полос от 32 Гц до 16 кГц. Измените уровни и нажмите «Сохранить текущий», чтобы вернуться к своим настройкам позже.

[![Эквалайзер MusiCenter и смена пресетов во время воспроизведения fell asleep — reidenshi. Живые обои «Прилив»](./assets/equalizer.gif)](./assets/full/equalizer.gif?raw=true)

**Кроссфейд** соединяет конец одной песни с началом другой. В разделе «Воспроизведение» включите «Плавный переход» и выберите длительность от 2 до 12 секунд. Там же можно вывести в плеер регулятор скорости. За реверберацию отвечает кнопка **Reverb**.

<a name="themes"></a>

## <img src="./assets/icons/themes.svg" width="30" align="middle" alt=""> &nbsp;Живые темы

В **Настройках → Живые темы** есть семь анимированных фонов. В этой демонстрации «Шёлк», «Прилив» и «Ирис» сменяют друг друга в оранжевой палитре SoundCloud. Ещё четыре варианта — «Послесвечение», «Орбита», «Фокус» и «Маяк».

[![СаундВолна на главной странице MusiCenter с живыми обоями «Шёлк», «Прилив» и «Ирис»](./assets/themes.gif)](./assets/full/themes.gif?raw=true)

Чтобы менять оттенки вместе с музыкой, включите **АвтоТема → Подстраивать под обложку трека**. Цвета обложки появятся в интерфейсе, на живом фоне, в СаундВолне и Dynamic Island. Когда обложки нет, плеер вернётся к цветам выбранной темы.

<a name="library"></a>

## <img src="./assets/icons/library.svg" width="30" align="middle" alt=""> &nbsp;Библиотека и офлайн

### Как перенести любимую музыку

1. Откройте **Настройки → Импорт** и выберите Яндекс Музыку, VK Музыку или Spotify.
2. Следуйте подсказкам выбранного сервиса. Окно импорта можно свернуть, пока MusiCenter ищет совпадения в SoundCloud.
3. Откройте созданный плейлист и проверьте версии треков. Если у песни есть несколько ремиксов, нужный вариант можно найти вручную через поиск.

### Как слушать без интернета

Включите **«Скачанные треки»** в настройках. MusiCenter автоматически сохраняет часто прослушиваемые песни. Перед поездкой откройте раздел «Скачанные треки» и проверьте, какие записи уже доступны на компьютере.

**В фоновом режиме** можно свернуть MusiCenter в трей. Музыка продолжит играть, а анимации главного окна приостановятся.

<a name="keys"></a>

## <img src="./assets/icons/keys.svg" width="30" align="middle" alt=""> &nbsp;Горячие клавиши

| Действие | Клавиши |
| :--- | :--- |
| Воспроизведение или пауза | <kbd>Пробел</kbd> |
| Предыдущий или следующий трек | <kbd>Ctrl</kbd> + <kbd>←</kbd> / <kbd>→</kbd> |
| Громкость с шагом 5 % | <kbd>Ctrl</kbd> + <kbd>↑</kbd> / <kbd>↓</kbd> |
| Выключить или вернуть звук | <kbd>Ctrl</kbd> + <kbd>M</kbd> |
| Показать или скрыть очередь | <kbd>Q</kbd> |
| Закрыть очередь или отменить перетаскивание | <kbd>Esc</kbd> |
| Полноэкранный режим | <kbd>F11</kbd> |

<a name="install"></a>

## <img src="./assets/icons/install.svg" width="30" align="middle" alt=""> &nbsp;Запуск на Windows

[Скачайте MusiCenter 3.0.9 для Windows x64](https://github.com/st1cklett/MusiCenter_SoundCloud_Deskstop/releases/download/3.0.9/MusiCenter-3.0.9.exe) и запустите EXE. Интерфейс и дополнения уже в пакете. Если на компьютере нет Microsoft Edge WebView2, при первом запуске приложение предложит установить его из встроенного пакета.

### Сборка из исходников на Rust

Основа приложения — **Rust и Tauri 2**. Интерфейс написан на JavaScript, HTML и CSS и встраивается в EXE при сборке.

1. Скачайте [архив исходников 3.0.9](https://github.com/st1cklett/MusiCenter_SoundCloud_Deskstop/releases/download/3.0.9/MusiCenter-3.0.9.zip) из релиза и распакуйте его.
2. Установите [Rust для Windows](https://rustup.rs/) и Visual Studio Build Tools с компонентами C++ и Windows SDK.
3. Откройте PowerShell в папке `MusiCenter-3.0.9`, где находится каталог `rust`.

```powershell
cargo build --release --locked --manifest-path rust/tauri/Cargo.toml
.\rust\tauri\target\release\musicenter-tauri-prototype.exe
```

> Публичный архив содержит код клиента. Закрытые сервисы, ключи интеграций и исполняемые файлы дополнений в него не входят. Чтобы слушать музыку без настройки сервисов, скачайте [готовую сборку](https://github.com/st1cklett/MusiCenter_SoundCloud_Deskstop/releases/latest).

<p align="center"><img src="./assets/groove.svg" width="100%" alt=""></p>

<p align="center">
  <a href="#guide"><strong>К разделам ↑</strong></a> &nbsp;·&nbsp;
  <a href="https://github.com/st1cklett/MusiCenter_SoundCloud_Deskstop/releases"><strong>Все версии</strong></a> &nbsp;·&nbsp;
  <a href="https://github.com/st1cklett/MusiCenter_SoundCloud_Deskstop/blob/main/LICENSE">Лицензия MIT</a> &nbsp;·&nbsp;
  <a href="https://github.com/zxcloli666/SoundCloud-Desktop">Исходный проект SoundCloud Desktop</a>
</p>

