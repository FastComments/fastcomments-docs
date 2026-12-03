Ustvari nov preizkusni račun za AI agenta brez človeške registracije. Za klic tega ni potreben API ključ.

Odgovor vsebuje ID najemnika (tenant id), API ključ, ki takoj deluje proti REST API in MCP strežniku, ter URL za prevzem računa. URL za prevzem posredujte človeku, za katerega delate: njegova odprtje, medtem ko je prijavljen v FastComments, poveže račun z njim. Neprevzeti računi in njihovi ključi se izbrišejo 72 ur po ustvarjanju. Do prevzema ima račun standardne omejitve preizkusnega obdobja.

## Odgovor

Vrne: [`CreateAgentTenantResponse`](https://github.com/FastComments/fastcomments-php/blob/main/lib/Model/CreateAgentTenantResponse.php)

## Primer

[inline-code-attrs-start title = 'Primer createAgentTenant'; type = 'php'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<?php
require_once(__DIR__ . '/vendor/autoload.php');



$apiInstance = new FastComments\Client\Api\DefaultApi(
    // Če želite uporabiti prilagojen http odjemalec, podajte svojega odjemalca, ki implementira `GuzzleHttp\ClientInterface`.
    // To je neobvezno, `GuzzleHttp\Client` bo uporabljen kot privzet.
    new GuzzleHttp\Client()
);

$create_agent_tenant_body = new \FastComments\Client\Model\CreateAgentTenantBody(); // \FastComments\Client\Model\CreateAgentTenantBody


try {
    $result = $apiInstance->createAgentTenant($create_agent_tenant_body);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling DefaultApi->createAgentTenant: ', $e->getMessage(), PHP_EOL;
}
[inline-code-end]