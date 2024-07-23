# ⚠️ Для создания кастомизации вам нужно знать основы CSS и уметь пользоваться `DevTools` (`Ctrl+Shift+I`) после патча Яндекс Музыки. ⚠️

## Создание темы

1. **Создание темы в PulseSync**:
    - Нажмите на кнопку "Создать тему" в приложении PulseSync.
    - Дайте название вашей теме, например MyFirstTheme.

2. **Создание файла metadata.json**:
    - В папке MyFirstTheme будет файл metadata.json. Вот его структура:

```json
{
    "image": "image.jpg",       // Картинка темы
    "name": "Name theme",       // Название темы
    "author": "Your Name",      // Имя автора
    "description": "A stylish theme.",  // Краткое описание темы
    "version": "1.0.0",         // Версия темы
    "css": "style.css",         // Файл со стилем
    "script": "script.js"       // Файл со скриптом
}
```

**Важно:** файлы `style.css`, `script.js` и `image.jpg` должны называться именно так, как указано.

## Использование API в script.js
Вы можете использовать API-запросы для дополнения вашей темы. 

### Пример API-запроса для получения изображения артиста:

- **id**: 12884342 (пример)
- **size**: 1000x1000

```http
GET http://localhost:4000/api/v1/artist/avatar/{artistId}/{size}
```
```javascript
// Функция для выполнения API-запроса и получения изображения артиста
async function getArtistAvatar(artistId, size) {
    const url = `http://localhost:4000/api/v1/artist/avatar/${artistId}/${size}`;
    
    try {
        const response = await fetch(url);
        if (!response.ok) {
            throw new Error(`Ошибка HTTP: ${response.status}`);
        }
        const imageBlob = await response.blob();
        const imageUrl = URL.createObjectURL(imageBlob);
        
        // Вставка изображения в элемент на странице
        document.getElementById('artist-avatar').src = imageUrl;
    } catch (error) {
        console.error('Ошибка при получении изображения артиста:', error);
    }
}

// Пример вызова функции
const artistId = 12884342;
const size = '1000x1000';
getArtistAvatar(artistId, size);
```
_Другие запросы пока не требуются._

## **Управление папкой Assets**:

- Создайте папку "Assets" после поместите нужный файл в эту папку любого формата, вы можете получить файлы списком по http://127.0.0.1:19582/assets
- Чтоб получить ссылку на файл нужно перейти по ссылке (например) http://127.0.0.1:19582/assets/Image.png

## Другое
- Тема применяется автоматически.
- Если тема не отображается, перезапустите приложение (Ctrl+R) или любым другим удобным способом.