Wagtail укључује функцију коментара у уређивачу страница. Уредници је користе да остављају белешке на пољима странице и да одговарају једни другима у админ делу. Ови коментари се не приказују посетиоцима сајта и нису повезани са FastComments. Оба могу да се користе на истом сајту.

Админ коментари су подразумевано омогућени. Контролишу се помоћу Django подешавања:

[inline-code-attrs-start title = 'Искључи Wagtail админ коментаре'; type = 'python'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
WAGTAILADMIN_COMMENTS_ENABLED = False
[inline-code-end]

Ово подешавање нема утицаја на FastComments виџет. FastComments коментари се модеришу у вашем [FastComments налогу](https://fastcomments.com/auth/my-account), а не у Wagtail админ делу.