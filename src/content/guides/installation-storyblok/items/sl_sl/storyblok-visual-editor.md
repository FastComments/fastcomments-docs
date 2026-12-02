Vizualni urejevalnik naloži predogledni URL frontend-a, nastavljen pod Settings > Visual Editor, v iframe. Storyblok zahteva, da je predogled postrežen prek HTTPS. FastComments widget deluje na tej strani tako kot na javnem spletnem mestu, zato je podvržen isti preveritvi domene.

Obstajata dva načina za upravljanje widgeta v Vizualnem urejevalniku.

#### Prikaz widgeta v Vizualnem urejevalniku

Dodajte domeno predoglednega URL-ja na [stran za konfiguracijo domen](https://fastcomments.com/auth/my-account/configure-domains) vašega FastComments računa. Widget v predogledu naloži isto nit kot javna stran, ker je `urlId` UUID zgodbe na obeh mestih. Komentarji, objavljeni iz predogleda, so pravi komentarji na tej niti.

#### Skrivanje widgeta v Vizualnem urejevalniku

Vizualni urejevalnik doda parametre poizvedbe predoglednemu URL-ju, vključno s `_storyblok`, ki vsebuje numerični ID zgodbe, ki se ureja. Frontend lahko preveri ta parameter in preskoči widget. V ruti iz [Dodajanje FastComments bloka za urednike](#storyblok-fastcomments-block) izpustitev `storyUuid` povzroči, da blok ne izriše ničesar:

[inline-code-attrs-start title = 'src/app/blog/[slug]/page.js'; type = 'jsx'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import { notFound } from 'next/navigation';
import { apiClient, StoryblokBlock } from '@/lib/storyblok';

export default async function BlogPostPage({ params, searchParams }) {
    const { slug } = await params;
    const { _storyblok } = await searchParams;
    const inVisualEditor = _storyblok !== undefined;

    const { data, error } = await apiClient.stories.get(`blog/${slug}`, {
        query: { version: 'published' },
    });

    if (error?.response.status === 404) {
        notFound();
    }
    if (error) {
        throw error;
    }

    return (
        <StoryblokBlock
            block={data.story.content}
            storyUuid={inVisualEditor ? undefined : data.story.uuid}
        />
    );
}
[inline-code-end]

Branje `searchParams` povzroči, da Next.js izriše stran ob času zahteve namesto ob času gradnje. Če se predogled izvaja kot ločena namestitev, lahko namesto tega preverimo okoljsko spremenljivko, nastavljeno samo na tej namestitvi, kar ohranja javne strani statične.

Ta primer prikazuje samo upravljanje komentarjev. Nalaganje osnutka vsebine in posodobitve v živo v Vizualnem urejevalniku so obravnavane v [Storyblokovem vodniku za vizualni predogled v Next.js](https://www.storyblok.com/docs/quickstarts/nextjs/visual-preview).