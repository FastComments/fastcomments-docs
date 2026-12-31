נפתח עורך הקטעים (snippet editor). מעל אזור התוכן, בחרו `Code View`, ואז הדביקו את הקוד הבא לתוך אזור התוכן:

[inline-code-attrs-start title = 'קטע Smart Snippet של DropInBlog עבור FastComments'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<script async src="https://cdn.fastcomments.com/js/embed-v2-async.min.js"></script>
<div id="fastcomments-widget"></div>
<script>
    window.fcConfigs = [{
        target: '#fastcomments-widget',
        tenantId: 'demo'
    }];
</script>
[inline-code-end]

כאשר אתם מחוברים ל-FastComments, הקטע מכיל את מזהה הדייר (tenant ID) שלכם במקום `demo`. אם הוא עדיין מציג `tenantId: 'demo'`, התחברו וטענו מחדש את הדף הזה, או החליפו את `demo` במזהה הדייר שלכם.

תחת `Snippet Name` בצד ימין, הזינו שם כגון `FastComments`. השם מוצג רק בתוך DropInBlog. השאירו את `Active` במצב מופעל.

<div class="screenshot white-bg">
    <div class="title">קוד FastComments בעורך הקטעים</div>
    <img class="screenshot-image" src="/images/installation-guides/dropinblog-step-2-paste-code.png" alt="קוד ה-FastComments שהודבק לתוך ה-Code View של עורך ה-Smart Snippet של DropInBlog" />
</div>

כאשר הקטע נשמר, העורך מעצב מחדש את הקוד ומוסיף `<br>` בתוך ה-`<div>`. הדבר אינו משפיע על אזור התגובות.