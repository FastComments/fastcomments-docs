[api-resource-header-start name = 'Page Migrations'; route = 'POST /api/v1/pages/migrations'; creditsCost = 1; creditsVary = true; api-resource-header-end]

Cette route déplace les commentaires et les pages d'un `urlId` ou d'un domaine vers un autre, de la même manière que l'[outil de migration de domaine](/guide-migrations.html#migrating-domains) du tableau de bord. Jusqu'à 100 migrations peuvent être envoyées par requête. Elles s'exécutent dans l'ordre fourni, donc `a` vers `b` suivi de `b` vers `c` fonctionne.

Chaque migration a un `type` :

- `urlId` déplace la page dont le `urlId` correspond exactement à `from`. `post-1` ne correspond pas à `post-10`.
- `domain` recherche et remplace `from` dans chaque `urlId` et `url`, et met à jour le `domain` de chaque commentaire. Les deux valeurs doivent être un domaine, comme `old.example.com`.

Les commentaires, la page, les réactions de page, les votes, les notifications et les abonnements sont tous déplacés. Si une page existe déjà à `to`, les deux pages sont fusionnées.

La migration s'exécute comme une tâche par lots. La réponse contient un `batchJobId`. Interrogez [`GET /api/v1/batch-jobs/:id`](#batch-job-get-by-id) pour suivre sa progression. Une fois la tâche terminée, elle contient un résultat par migration, ainsi qu'un `undoId` que vous pouvez passer à [`POST /api/v1/pages/migrations/:undoId/undo`](#pages-migrations-undo-post) dans les 90 jours.

La requête est validée avant que quoi que ce soit ne soit mis en file d'attente. Si une migration est invalide, toute la requête échoue avec un `422` et rien ne s'exécute.

La mise en file d'attente d'une migration ne coûte rien. Lorsque la tâche se termine, elle coûte `1` crédit par `1000` commentaires migrés, avec un minimum de `1`.

[inline-code-attrs-start title = 'Exemple cURL de migrations de pages'; type = 'bash'; useDemoTenant = true; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl --request POST \
  --url 'https://fastcomments.com/api/v1/pages/migrations?tenantId=demo&API_KEY=DEMO_API_SECRET' \
  --header 'Content-Type: application/json' \
  --data '{
	"migrations": [
		{"from": "old-post-id", "to": "new-post-id", "type": "urlId"},
		{"from": "old.example.com", "to": "new.example.com", "type": "domain"}
	]
}'
[inline-code-end]

[inline-code-attrs-start title = 'Structure de la requête de migrations de pages'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface PageMigrationsQueryParams {
    tenantId: string
    API_KEY: string
}

interface PageMigrationsBody {
    /** Exécutées dans l'ordre fourni. 100 au maximum. **/
    migrations: PageMigration[]
}

interface PageMigration {
    /** 1000 caractères au maximum. Les espaces de début et de fin sont supprimés. **/
    from: string
    /** Doit être différent de "from". 1000 caractères au maximum. **/
    to: string
    /** "urlId" ne correspond qu'au urlId exact. "domain" recherche et remplace la valeur dans chaque urlId et url. **/
    type: 'urlId' | 'domain'
}
[inline-code-end]

[inline-code-attrs-start title = 'Structure de la réponse de migrations de pages'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface PageMigrationsResponse {
    status: 'success' | 'failed'
    /** Inclus en cas d'échec. **/
    code?: 'missing-tenant-id' | 'invalid-tenant-id' | 'invalid-api-key' | 'missing-api-key' | 'missing-migrations' | 'too-many-migrations' | 'invalid-migration' | 'internal'
    /** Inclus en cas d'échec. Pour invalid-migration, indique l'index de la première migration invalide. **/
    reason?: string
    /** À passer à GET /api/v1/batch-jobs/:id pour la progression et le résultat. **/
    batchJobId?: string
}
[inline-code-end]

#### Notes

- Les tâches d'un même tenant s'exécutent une à la fois, la plus ancienne en premier. Une seconde migration attend que la première soit terminée.
- `PATCH /api/v1/pages/:id` avec un nouveau `urlId` ne modifie que la page, pas ses commentaires. Utilisez cette route pour déplacer les commentaires d'une page.