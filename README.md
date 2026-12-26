# The Freedays

PWA familiar en català, separada d'À nous. El servidor (Supabase) controla el codi familiar, les dades privades, la ruleta mensual i els avisos.

## Desenvolupament
Des de la carpeta, `python3 -m http.server 8080`. La demostració usa dades fictícies al navegador. No és un compte sincronitzat.

## Desplegament
1. Crea un projecte **nou** de Supabase. Mantén activada la confirmació de correu o configura el teu SMTP.
2. Executa `supabase/schema.sql` al SQL Editor. Les taules són privades; les funcions RPC comproven l'usuari i el grup.
3. A `config.js` posa la URL i clau pública (publishable o anon) del projecte. Mai la service role ni cap secret. A Authentication configura la URL de GitHub Pages com a Site URL.
4. Genera un parell VAPID amb `npx web-push generate-vapid-keys`. Desa la clau pública a `config.js`; la privada només a secrets de la funció. Configura també `FD_VAPID_SUBJECT` (mailto d'un contacte administratiu) i `FD_CRON_SECRET` (secret aleatori llarg).
5. Amb la CLI de Supabase i sessió autoritzada: `supabase link --project-ref PROJECT_REF`, `supabase functions deploy dispatch-push --no-verify-jwt`. Configura els quatre secrets de la funció. La funció valida el secret de cron i fa servir la service role del servidor.
6. A Supabase Cron, programa cada minut una petició POST HTTPS a `https://PROJECT_REF.supabase.co/functions/v1/dispatch-push` amb capçalera `x-cron-secret` igual al secret (preferiblement via Vault). No publiquis el secret al repositori.
7. Publica els fitxers HTML, JS, CSS, PNG i manifest a GitHub Pages (arrel de main, HTTPS). En iPhone, instal·la des de Safari amb «Afegeix a la pantalla d'inici». Activa els avisos des de Configuració. Les notificacions Web Push requereixen suport del navegador, permís, connexió i el cron en funcionament.

## Regles
- El dia 1, una tirada per família; del 2 a final de mes, una proposta per membre per al mes següent. Fus horari Europa/Madrid al servidor.
- La ratxa compta mesos consecutius amb el repte completat, no dies. Un repte només incrementa una vegada; s'ha de completar dins del mes.
- Els plans familiars es creen al calendari amb una casella i es poden confirmar o marcar completats.
- Els avisos informen de canvis compartits (no de visites o lectures). Els avisos per dates, amb diversos intervals, surten pel servidor.
- Les fotografies es comprimeixen abans de desar-se. El prototip usa base64 a la base de dades; per a famílies amb milers de fotos, convé migrar a Supabase Storage privat i paginar.
- Es refresquen les dades cada 8 segons i quan es torna a obrir l'app.
