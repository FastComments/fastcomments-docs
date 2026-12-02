Da bi urednici mogli da uključuju ili isključuju komentare za pojedinačne unose, dodajte Boolean polje u tip sadržaja i proverite ga u frontendu pre renderovanja vidžeta.

#### Dodavanje polja u model sadržaja

1. U Contentful web aplikaciji idite na karticu Content model i otvorite tip sadržaja, na primer Blog Post.
2. Kliknite na Add field i izaberite Boolean.
3. Unesite `Comments Enabled` kao naziv i proverite da je ID polja `commentsEnabled`.
4. Kliknite na Add and configure. Opciono, postavite podrazumevanu vrednost u kartici Default value. Contentful primenjuje podrazumevane vrednosti na unose prilikom njihovog kreiranja.
5. Kliknite na Confirm, a zatim na Save da biste sačuvali tip sadržaja.

#### Provera polja u frontendu

Sledeća verzija Next.js stranice renderuje vidžet osim ako je polje `commentsEnabled` unosa `false`. Unosi koji su kreirani pre nego što je polje postojalo, a nemaju vrednost za njega, prikazuju komentare.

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

Ako ste prijavljeni na FastComments, gornji isečak koda sadrži vaš tenant ID. U suprotnom, zamenite `demo` svojim tenant ID-om.

Da biste prikazali komentare samo na unosima gde je urednik postavio polje na `true`, koristite `post.fields.commentsEnabled === true` umesto toga.

Sakrivanje vidžeta ne briše komentare unosa. Kada se polje vrati na prethodnu vrednost, postojeća nit se ponovo prikazuje jer je i dalje sačuvana pod ID-om unosa.

Da biste omogućili čitanje postojećih komentara uz sprečavanje novih, zadržite vidžet i prosledite `readonly={true}` komponenti umesto da je sakrijete. Pogledajte [Prevent New Replies & Disable Votes](/guide-customizations-and-configuration.html#readonly).