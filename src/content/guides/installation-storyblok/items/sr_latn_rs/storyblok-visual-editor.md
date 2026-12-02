Vizuelni editor učitava URL pregleda frontend-a, podešen pod Settings > Visual Editor, u iframe. Storyblok zahteva da pregled bude serviran preko HTTPS-a. FastComments vidžet radi na toj stranici kao na javnom sajtu, pa podleže istoj proveri domena.

Postoje dva načina za rukovanje vidžetom u Vizuelnom editoru.

#### Prikaz vidžeta u Vizuelnom editoru

Dodajte domen URL-a pregleda na [stranicu za konfiguraciju domena](https://fastcomments.com/auth/my-account/configure-domains) svog FastComments naloga. Vidžet u pregledu učitava istu nit kao javna stranica, jer je `urlId` UUID priče na oba mesta. Komentari objavljeni iz pregleda su pravi komentari na toj niti.

#### Sakrivanje vidžeta u Vizuelnom editoru

Vizuelni editor dodaje parametre upita na URL pregleda, uključujući `_storyblok`, koji sadrži numerički ID priče koja se uređuje. Frontend može da proveri ovaj parametar i preskoči vidžet. U ruti iz [Dodavanje FastComments bloka za urednike](#storyblok-fastcomments-block), izostavljanje `storyUuid` čini da blok ne renderuje ništa:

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

Čitanje `searchParams` čini da Next.js renderuje stranicu u trenutku zahteva umesto u trenutku build-a. Ako se pregled izvršava kao zaseban deployment, umesto toga može se proveriti environment promenljiva postavljena samo na tom deployment-u, čime javne stranice ostaju statične.

Ovaj primer prikazuje samo rukovanje komentarima. Učitavanje sadržaja u pripremi i live ažuriranja u Vizuelnom editoru pokriveni su u [Storyblok vodiču za Next.js vizuelni pregled](https://www.storyblok.com/docs/quickstarts/nextjs/visual-preview).