Vizualni editor učitava URL pregleda frontend aplikacije, postavljen pod Settings > Visual Editor, unutar iframe-a. Storyblok zahtijeva da pregled bude posluživan putem HTTPS-a. FastComments widget radi na toj stranici kao na javnoj stranici, pa je podložan istoj provjeri domene.

Postoje dva načina za rukovanje widgetom u Vizualnom editoru.

#### Prikaz widgeta u Vizualnom editoru

Dodajte domenu URL-a pregleda na [stranicu za konfiguraciju domena](https://fastcomments.com/auth/my-account/configure-domains) svog FastComments računa. Widget u pregledu učitava istu nit kao i javna stranica, jer je `urlId` UUID priče na oba mjesta. Komentari objavljeni iz pregleda su stvarni komentari na toj niti.

#### Sakrivanje widgeta u Vizualnom editoru

Vizualni editor dodaje parametre upita na URL pregleda, uključujući `_storyblok`, koji sadrži numerički ID priče koja se uređuje. Frontend može provjeriti ovaj parametar i preskočiti widget. U ruti iz [Dodavanje FastComments bloka za urednike](#storyblok-fastcomments-block), izostavljanje `storyUuid` čini da blok ne renderira ništa:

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

Čitanje `searchParams` tjera Next.js da renderira stranicu u trenutku zahtjeva umjesto u trenutku izgradnje. Ako se pregled izvodi kao zasebna implementacija, umjesto toga može se provjeriti varijabla okruženja postavljena samo na toj implementaciji, čime javne stranice ostaju statične.

Ovaj primjer prikazuje samo rukovanje komentarima. Učitavanje sadržaja nacrta i ažuriranja uživo u Vizualnom editoru pokriveni su u [Storyblokovom vodiču za vizualni pregled u Next.js-u](https://www.storyblok.com/docs/quickstarts/nextjs/visual-preview).