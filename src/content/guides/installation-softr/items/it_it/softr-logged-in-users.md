I frammenti di codice in questa guida non collegano FastComments agli account utente di Softr. I visitatori che hanno effettuato l'accesso all'app Softr non risultano automaticamente connessi a FastComments.

Softr documenta un oggetto `window.logged_in_user` per il codice personalizzato, con le proprietà `softr_user_email` e `softr_user_full_name`. Questi valori vengono letti nel browser e non costituiscono una prova dell'identità del visitatore.

Il collegamento sicuro degli account utente richiede il single sign-on (SSO) con un payload firmato su un server. Consulta la [Documentazione SSO](/guide-customizations-and-configuration.html#sso).

Non inserire un segreto API di FastComments in un blocco di Custom Code. Il codice nel blocco viene inviato al browser di ogni visitatore della pagina.