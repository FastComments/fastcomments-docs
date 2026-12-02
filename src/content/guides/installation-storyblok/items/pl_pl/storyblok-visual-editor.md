Edytor wizualny ładuje URL podglądu frontendu, ustawiony w Settings > Visual Editor, w ramce iframe. Storyblok wymaga, aby podgląd był serwowany przez HTTPS. Widget FastComments działa na tej stronie tak samo jak na publicznej stronie, więc podlega tej samej weryfikacji domeny.

Istnieją dwa sposoby obsługi widgetu w Edytorze Wizualnym.

#### Pokazywanie widgetu w Edytorze Wizualnym

Dodaj domenę URL podglądu do [strony konfiguracji domen](https://fastcomments.com/auth/my-account/configure-domains) swojego konta FastComments. Widget w podglądzie ładuje ten sam wątek co publiczna strona, ponieważ `urlId` to w obu miejscach UUID historii. Komentarze dodane z podglądu są prawdziwymi komentarzami w tym wątku.

#### Ukrywanie widgetu w Edytorze Wizualnym

Edytor Wizualny dodaje parametry zapytania do URL podglądu, w tym `_storyblok`, który zawiera numeryczny ID edytowanej historii. Frontend może sprawdzić ten parametr i pominąć widget. W trasie z [Dodawania bloku FastComments dla redaktorów](#storyblok-fastcomments-block), pominięcie `storyUuid` powoduje, że blok niczego nie renderuje:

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

Odczytywanie `searchParams` powoduje, że Next.js renderuje stronę w czasie żądania zamiast w czasie budowania. Jeśli podgląd działa jako osobne wdrożenie, zamiast tego można sprawdzić zmienną środowiskową ustawioną tylko na tym wdrożeniu, co pozwala zachować publiczne strony jako statyczne.

Ten przykład pokazuje tylko obsługę komentarzy. Ładowanie treści roboczych i aktualizacji na żywo w Edytorze Wizualnym jest opisane w [przewodniku podglądu wizualnego Storyblok dla Next.js](https://www.storyblok.com/docs/quickstarts/nextjs/visual-preview).