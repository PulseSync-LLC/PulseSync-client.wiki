# Создание пользовательских тем.
1. Для того что бы создать тему оформления, в приложении YMusic DRCP нажмите на "Директория со стилями".
2. Создайте папку с названием вашей темы, например `testtheme` и перейдите в неё.
3. В папке вашей темы создайте файлы `metadata.json` и `style.css`.
4. В файл `metadata.json` поместите следующий код:
> ```
> {
>     "image": "url",
>     "name": "Name theme",
>     "author": "Your Name",
>     "description": "A stylish theme.",
>     "version": "1.0.0",
>     "css": "style.css"
> }
> ```
5. В файл `style.css` поместите следующий код:
> ```
> .ym-dark-theme {
>     --ym-background-color-primary-enabled-basic: #58c1d1;
>     --ym-background-color-primary-enabled-content: #102117;
>     --ym-background-color-primary-enabled-popover: rgb(113 66 66 / 90%);
>     --ym-background-color-primary-enabled-vibe: linear-gradient(180deg,#514141,#b15656);
> }
> ```

## Установка пользовательских тем.
1. Выбрать вашу пользовательскую тему для Yandex Music вы можете в разделе `Стилизация`, подпункте `Выбор стилей`. Тема применяется автоматически после выбора.
2. Если после создания тема не отображается в приложении, перезапустите приложение сочетанием клавиш `Ctrl+R` или любым другим удобным вам способом.
3. Для сброса пользовательской темы в приложении YMusic DRPC выберите стиль `Default`, а в приложении Yandex Music нажмите сочетание клавиш `Ctrl+R`.

### Переменные файла `metadata.json`.
* Переменная `"image"` позволяет установить пользовательский значок темы в YMusic DRPC. Принимает в себя изображения (`.GIF .JPEG .JPG .PNG`), лежащие на компьютере пользователя.
* Переменная `"name"` позволяет устанавливать пользовательское имя темы в YMusic DRPC. Принимает в себя текстовые данные типа `string`.
* Переменная `"author"` позволяет устанавливать пользовательское имя автора темы в YMusic DRPC. Принимает в себя текстовые данные типа `string`.
* Переменная `"description"` позволяет устанавливать пользовательское описание темы в YMusic DRPC. Принимает в себя текстовые данные типа `string`.
* Переменная `"version"` позволяет устанавливать пользовательское имя темы в YMusic DRPC. Принимает в себя числовое значение типа `number`.
* Переменная `"css"` указывает название для файла стилей. 

#### Переменные файла `style.css`.
* Переменная `--ym-background-color-primary-enabled-basic` используется для управления цветом в поле basic приложения Yandex Music. Например `--ym-background-color-primary-enabled-basic: #fff;` установит белый цвет, а `--ym-background-color-primary-enabled-basic: rgb(13 42 66 / 90%);` установит фаянсовый цвет. Все цветовые хеш `#` и rgb коды вы можете найти в интернете.
* Переменная `--ym-background-color-primary-enabled-content` используется для управления цветом в поле content приложения Yandex Music. Управление цветом аналогично предыдущей переменной.
* Переменная `--ym-background-color-primary-enabled-popover` используется для управления цветом в поле popover приложения Yandex Music. Управление цветом аналогично предыдущей переменной.
* Переменная `--ym-background-color-primary-enabled-vibe` используется для управления градиентом в поле vibe приложения Yandex Music. Управляется через стандартную CSS конструкцию `linear-gradient()`.
* Другие переменные для кастомизации вы можете посмотреть в приложении Yandex Music через `DevTools` (`Ctrl+Shift+I`).

<p align="center">
   <a href="https://discord.gg/qy42uGTzRy">
      <img width="45%" alt="1" src="https://github.com/Maks1mio/YMusic-DRPC/assets/72875762/24167662-84fe-4089-9192-95af25836aec">
   </a>
</p>


