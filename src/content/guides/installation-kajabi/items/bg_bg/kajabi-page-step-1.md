Страниците и landing страниците на Kajabi поддържат блок Custom Code. Kajabi изпълнява JavaScript в този блок, когато е обвит в `<script>` тагове, каквито включва snippet-ът на FastComments.

1. От Dashboard отворете таба `Website` и отворете страницата в редактора на страници. Landing страниците са изброени под `Website` > `Landing Pages`.
2. Отворете секцията, където трябва да се появят коментарите, и кликнете `Add block`.
3. Изберете `Custom Code`.
4. Поставете следния код в полето `Code`.
5. Запазете страницата.

[code-example-start config = {}; title = 'Код за коментари на Kajabi страница'; isFunctional = false; code-example-end]

Всяка страница получава собствена нишка с коментари, идентифицирана по адреса на страницата.

Не поставяйте snippet-а в областта `Custom Code` на таба `Settings` на страницата. Kajabi не приема `<script>` тагове в това поле.