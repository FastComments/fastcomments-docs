Če želite urednikom omogočiti vklop ali izklop komentarjev za posamezne vnose, dodajte Boolean polje v vrsto vsebine in ga preverite v frontendu pred prikazom pripomočka.

#### Dodajanje polja v model vsebine

1. V spletni aplikaciji Contentful pojdite na zavihek Content model in odprite vrsto vsebine, na primer Blog Post.
2. Kliknite Add field in izberite Boolean.
3. Vnesite `Comments Enabled` kot ime in preverite, da je ID polja `commentsEnabled`.
4. Kliknite Add and configure. Po želji nastavite privzeto vrednost v zavihku Default value. Contentful uporabi privzete vrednosti za vnose ob njihovem ustvarjanju.
5. Kliknite Confirm, nato kliknite Save, da shranite vrsto vsebine.

#### Preverjanje polja v frontendu

Naslednja različica strani Next.js prikaže pripomoček, razen če je polje `commentsEnabled` vnosa `false`. Vnosi, ustvarjeni pred obstojem polja, ki nimajo za to polje vrednosti, prikazujejo komentarje.

[inline-code-attrs-start title = 'app/blog/[slug]/page.js'; type = 'jsx'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import { notFound } from 'next/navigation';
import { FastComments } from 'fastcomments-nextjs';
import { getPostBySlug } from '@/lib/contentful';

export default async function BlogPostPage({ params }) {
    const { slug } = await params;
    const post = await getPostBySlug(slug);

    if (!post) {
        notFound();
    }

    const showComments = post.fields.commentsEnabled !== false;

    return (
        <article>
            <h1>{post.fields.title}</h1>
            {showComments && (
                <FastComments
                    key={post.sys.id}
                    tenantId="demo"
                    urlId={post.sys.id}
                />
            )}
        </article>
    );
}
[inline-code-end]

Če ste prijavljeni v FastComments, zgornji izsek vsebuje vaš ID najemnika. V nasprotnem primeru zamenjajte `demo` z vašim ID-jem najemnika.

Če želite prikazati komentarje samo na vnosih, kjer je urednik nastavil polje na `true`, namesto tega uporabite `post.fields.commentsEnabled === true`.

Skritje pripomočka ne izbriše komentarjev vnosa. Ko se polje spremeni nazaj, se obstoječa nit znova prikaže, ker je še vedno shranjena pod ID-jem vnosa.

Če želite omogočiti branje obstoječih komentarjev, hkrati pa preprečiti nove, pripomoček ohranite in komponenti namesto skritja posredujte `readonly={true}`. Glejte [Prevent New Replies & Disable Votes](/guide-customizations-and-configuration.html#readonly).