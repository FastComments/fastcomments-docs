Da bi urednici mogli uključivati ili isključivati komentare za pojedinačne unose, dodajte Boolean polje u content type i provjerite ga u frontendu prije prikaza widgeta.

#### Dodavanje polja u content model

1. U Contentful web aplikaciji idite na karticu Content model i otvorite content type, na primjer Blog Post.
2. Kliknite Add field i odaberite Boolean.
3. Unesite `Comments Enabled` kao naziv i provjerite je li ID polja `commentsEnabled`.
4. Kliknite Add and configure. Po želji postavite zadanu vrijednost u kartici Default value. Contentful primjenjuje zadane vrijednosti na unose prilikom njihovog stvaranja.
5. Kliknite Confirm, a zatim kliknite Save za spremanje content typea.

#### Provjera polja u frontendu

Sljedeća verzija Next.js stranice prikazuje widget osim ako je polje `commentsEnabled` unosa postavljeno na `false`. Unosi koji su stvoreni prije nego što je polje postojalo, a nemaju vrijednost za njega, prikazuju komentare.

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

Ako ste prijavljeni u FastComments, gornji isječak sadrži vaš tenant ID. U suprotnom, zamijenite `demo` svojim tenant ID-om.

Da biste prikazali komentare samo na unosima gdje je urednik postavio polje na `true`, koristite `post.fields.commentsEnabled === true` umjesto toga.

Sakrivanje widgeta ne briše komentare unosa. Kada se polje vrati na prethodnu vrijednost, postojeća nit se ponovno prikazuje jer je i dalje pohranjena pod ID-om unosa.

Da biste omogućili čitanje postojećih komentara uz sprječavanje novih, zadržite widget i proslijedite `readonly={true}` komponenti umjesto da je sakrijete. Pogledajte [Prevent New Replies & Disable Votes](/guide-customizations-and-configuration.html#readonly).