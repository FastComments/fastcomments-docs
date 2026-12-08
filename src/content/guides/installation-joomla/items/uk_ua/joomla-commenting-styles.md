Налаштування **Commenting Style** плагіна визначає, який віджет відображається на сторінці окремої статті. Модуль Widget може показувати інший стиль на будь-якій сторінці, зокрема поруч із коментарями плагіна.

### Comments

Деревоподібні коментарі під статтею, з відповідями, @mentions, голосуванням, дзвіночком сповіщень та присутністю онлайн. Це значення за замовчуванням.

### Live Chat

Чат-кімната в реальному часі під статтею.

### Collab Chat

Читачі виділяють текст у статті, щоб розпочати обговорення, прив'язане до нього. Віджет коментарів під статтею не відображається.

<div class="screenshot white-bg">
    <div class="title">Collab Chat на статті Joomla</div>
    <img class="screenshot-image" src="/images/installation-guides/joomla-collab-chat.webp" alt="Collab Chat на статті Joomla" />
</div>

### Collab Chat + Comments

Обговорення на основі виділення тексту в статті, а також віджет коментарів під нею.

### Image Chat

Читачі натискають на точку на зображенні в статті, щоб відкрити обговорення, прив'язане до цієї точки.

<div class="screenshot white-bg">
    <div class="title">Image Chat на статті Joomla</div>
    <img class="screenshot-image" src="/images/installation-guides/joomla-image-chat.webp" alt="Image Chat на статті Joomla" />
</div>

<sup>Зверніть увагу!</sup> Collab Chat та Image Chat прив'язуються до тіла статті. Плагін використовує контейнер тіла статті зі стандартних макетів Joomla та повертається до основної області вмісту сторінки для шаблонів, які його змінюють. У модулі Widget налаштування **Content Selector** явно задає відповідний елемент.