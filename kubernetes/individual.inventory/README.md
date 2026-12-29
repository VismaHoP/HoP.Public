# Individuālā inventāra moduļa palaišana Kubernetes vidē

`CNS.App.IndividualInventory` nodrošina individuālā inventāra uzskaiti, pieteikšanu, saskaņošanu un izsniegšanu. Šīs mapes manifesti papildina [HoP.Public Kubernetes konfigurāciju](https://github.com/VismaHoP/HoP.Public/tree/master/kubernetes). Tie izveido moduli `cnsindividualinventory` un tā PostgreSQL serveri `cnsindividualinventory-postgres`. Lietotāji modulim piekļūst caur HoP, tāpēc atsevišķs publisks `Ingress` nav vajadzīgs.

| Fails | Saturs |
| --- | --- |
| [cns.app.individualinventory.yaml](cns.app.individualinventory.yaml) | Modulis: `Service`, `ConfigMap`, `ServiceAccount` un `Deployment`. |
| [cns.app.individualinventory.postgres.yaml](cns.app.individualinventory.postgres.yaml) | Neobligāts: moduļa PostgreSQL 17 ar 10 GiB pastāvīgo disku, kuram var pieslēgties tikai modulis. |

Modulim jādarbojas vienā eksemplārā (`replicas: 1`), jo migrācijas un fona procesi izpildās katrā eksemplārā.

## 1. Sagatavo vidi

1. Palaid HoP pamatservisus [HoP pirmās startēšanas secībā](https://github.com/VismaHoP/HoP.Public/blob/master/kubernetes/README.md). Piemērā modulis, Gateway un FTG darbojas vienā Kubernetes vārdtelpā (`namespace`).
2. Pirmajā instalācijā pārbaudi, vai HoP datubāzē ir reģistrēta lietotne, modulis, lomas un iestatījumi. Ja nav, izpildi [HopPrepare](../HopPrepare/) SQL skriptus numerācijas secībā. Pēc tam izveido rezerves kopiju, atkārtoti palaid `hop.secretsjob` un pārstartē visus HoP servisus, kā aprakstīts [HoP atjaunināšanas instrukcijā](https://github.com/VismaHoP/HoP.Public/blob/master/kubernetes/README.md). Job pāršifrē moduļa rindu ar šīs instalācijas atslēgu. Job katrā palaišanā rotē HoP servisu noslēpumus, tāpēc nepalaid to bez vajadzības.
3. Katram klientam (tenantam) izvēlies savu datubāzes nosaukumu. Iekļautajā PostgreSQL modulis trūkstošās datubāzes izveido pats. Ja lieto ārēju PostgreSQL, nepielieto `cns.app.individualinventory.postgres.yaml` un datubāzes sagatavo iepriekš. Startējot modulis pirms reģistrēšanās Gateway automātiski izpilda migrācijas visām konfigurētajām datubāzēm. Datubāzes lietotājam vajadzīgas tiesības veidot un mainīt shēmas objektus.
4. Aizpildi vērtības no nākamās sadaļas tabulas. `kubectl apply` vietturi `${registryURL}` pats neaizstāj.

## 2. Konfigurē moduli

### Mainīgie, kurus visticamāk vajadzēs mainīt

Manifestā aizstāj `${registryURL}` ar reģistra adresi un prefiksu bez `https://` un beigu `/`. Manifests izmanto tagu `latest`, tāpēc katrā poda startēšanas reizē tiek paņemta jaunākā izlaistā moduļa versija.

| Obligāts | Mainīgais | Piemēra vērtība | Apraksts |
|----------|-----------|-----------------|----------|
| ✅ | `Tenants__0__ConnectionString` | `Host=<serveris>;Port=5432;Database=<datubāze>;Username=<lietotājs>;Password=<parole>` | Tenanta PostgreSQL datubāze. |
| ✅ | `Tenants__0__ClientId` | `<Gateway klienta ID>` | Klienta ID no Gateway. Ar vairākiem tenantiem bez tā modulis nestartē. |
| ✅ | `Tenants__0__FirmId` | `10` | Horizon firmas ID. Ar vairākiem tenantiem bez tā modulis nestartē. |
| ✅ | `Tenants__0__RestLogin` | `<Horizon lietotājs>` | Horizon lietotājs fona procesiem. |
| ✅ | `Tenants__0__FtgHost` | `http://ftg:8080` | FTG adrese. |
| ✅ | `Tenants__0__CalendarID` | `1` | Horizon darba laika kalendāra PK. |
| ✅ | `Tenants__0__SchemaPk` | `12345` | Horizon grāmatošanas shēmas PK inventāra dokumentiem. |
| ✅ | `Tenants__0__InventoryMovingDocumentTemplateCode` | `<sagataves kods>` | Inventāra pārvietošanas dokumenta sagatave. |
| ✅ | `Tenants__0__ResponsiblePersonDocTypeCode` | `<dokumenta tipa kods>` | Dokumenta tips, ar kuru izveido jaunu atbildīgo personu. |
| ✅ | `Tenants__0__PrincipalRequestsUnit__0` | `<struktūrvienības kods>` | Struktūrvienības, no kurām nosaka saskaņotājus. |
| ✅ | `Tenants__0__ResponsibleUserTypeCodes__0` | `<tipa kods>` | Inventāra atbildīgo personu tipi. |
| ✅ | `Tenants__0__InventoryUserCodes__0` | `<tipa kods>` | Inventāra lietotāju tipi. |
| ✅ | `Tenants__0__UserTypeForNewInventoryResponsible` | `<tipa kods>` | Tips jaunai atbildīgajai personai. Tam jābūt arī `InventoryUserCodes` sarakstā. |
| ❌ | `Tenants__0__RequestApproverIsSuperuser` | `<īpašības kods>` | Personām ar šo īpašību pieteikumus saskaņo virslietotājs. |
| ❌ | `Tenants__0__ForwardRequestToSuperuser` | `<īpašības kods>` | Ja īpašība ir pirmajam saskaņotājam, pieteikumu pārsūta virslietotājam. |
| ❌ | `Tenants__0__RequestsSuperuser` | `<īpašības kods>` | Īpašība, pēc kuras atrod galvenos saskaņotājus. |
| ❌ | `H2OGateWay` | `http://gateway:8080/` | Jāmaina, ja Gateway ir citā vārdtelpā. |
| ❌ | `H2OApplicationHost` | `http://cnsindividualinventory:8080` | Adrese, pa kuru Gateway sasniedz moduli. Nelieto `localhost`. |
| ❌ | `Caching__IntervalSeconds` | `180` | Cik bieži atjauno Horizon datus. |
| ❌ | `NotificationSettings__IsEnabled` | `true` / `false` | E-pasta paziņojumi. |
| ❌ | `RequestApprovalDisabled` | `true` / `false` | `true` izslēdz pieteikumu saskaņošanu. |

`Tenants__0__` ir pirmais tenants, `Tenants__1__` otrais. Šajā instrukcijā `Tenants` vērtības glabā failā `tenants.json`, kur `Tenants__0__ClientId` atbilst pirmā saraksta elementa `ClientId`. Pārējos mainīgos norāda manifesta `ConfigMap` sadaļā.

Norādi visas `Tenants` vērtības, arī neobligātās. Trūkstošās pirmajam tenantam klusi tiek paņemtas no image iekļautā `appsettings.json`, kur ir citas vides piemēri. Neobligātu īpašības kodu izslēdz ar tukšu vērtību `""`.

PostgreSQL manifestā pirms pirmās palaišanas pārbaudi diska izmēru (`storage: 10Gi`). Ja klasterī nav noklusētās diska klases, pie `accessModes` pievieno `storageClassName`.

### Visi `ConfigMap` iestatījumi

Dubultā pasvītrojuma zīme `__` nosaukumā atdala .NET konfigurācijas līmeņus.

| Iestatījums | Nozīme |
| --- | --- |
| `H2OGateWay` | Gateway iekšējā adrese, pēc noklusējuma `http://gateway:8080/`. |
| `H2OApplicationHost` | Adrese, pa kuru Gateway sasniedz moduli: `http://cnsindividualinventory:8080`. Nelieto `localhost`. |
| `ListenUrls__0` | Adrese, kurā konteinerā klausās lietotne: `http://0.0.0.0:8080/`. |
| `LogConsoleMinLevel`, `LogFileMinLevel` | Piemērā žurnāls no `Info` līmeņa tiek izvadīts konsolē, nevis failā. |
| `LogFileDirectory` | Kļūdu un lēno vaicājumu žurnāli vienmēr tiek rakstīti arī failos. Pārējā konteinera failu sistēma ir tikai lasāma, tāpēc nemaini šo ceļu. Pārstartējot podu, faili tiek dzēsti. |
| `Caching__Enabled` | Ieslēdz Horizon datu kešatmiņas atjaunošanu. |
| `NotificationSettings__IsEnabled` | Paziņojumi sākotnēji izslēgti. Pirms ieslēgšanas konfigurē `cnsmailer`, Quartz grafiku (`NotificationSettings__NotificationsCron`) un e-pasta veidnes ar konteinerā pieejamiem ceļiem. |

### Noslēpumu faili

Nokopē abus piemērus ārpus repozitorija un aizpildi. Pirmais, `identity.json` ([piemērs](examples/identity.example.json)), satur moduļa HoP noslēpumus, kurus Visma nodod atsevišķi.

`ApplicationSecret` jāatbilst moduļa rindai HoP datubāzē, tāpēc neģenerē to pats. Sīkāk: [Noslēpumi](../README.md#noslēpumi).

Otrais, `tenants.json` ([piemērs](examples/tenants.example.json)), satur tenantus un datubāzes savienojumus.

Aizstāj piemēra vērtības ar savas vides datiem, tostarp `FirmId`, un pielāgo Horizon kalendāru, dokumentu tipus, shēmu un lietotāju kodus. Katram tenantam vajadzīgs unikāls `Id` un unikāls `ClientId` un `FirmId` pāris. `RestLogin` un `FtgHost` nepieciešami Horizon fona procesiem.

Iekļautajam PostgreSQL savienojuma virknē norādi serveri `cnsindividualinventory-postgres`, lietotāju `cnsindividualinventory` un 3. solī izvēlēto paroli.

## 3. Palaid moduli

Komandas izpildi PowerShell no šīs mapes. Norādi esošo HoP vārdtelpu, sagatavoto failu ceļus un reģistra lietotāju ar lasīšanas tiesībām (GitHub reģistram — marķieri ar `read:packages`). Abus moduļa `Secret` izveido pats, jo `hop.secretsjob` šim modulim tos neveido.

```powershell
$ns = 'hop'
$identity = 'C:\HoP\config\identity.json'
$settings = 'C:\HoP\config\tenants.json'
$registryServer = '<reģistra serveris>'
kubectl -n $ns create secret generic hop-secrets-cnsindividualinventory --from-file="appsettings.Secrets.json=$identity"
kubectl -n $ns create secret generic cnsindividualinventory-tenants --from-file="appsettings.Secrets.json=$settings" --dry-run=client -o yaml | kubectl -n $ns apply -f -
$dbCredential = Get-Credential -UserName cnsindividualinventory -Message 'PostgreSQL parole'
kubectl -n $ns create secret generic cnsindividualinventory-postgres --from-literal="password=$($dbCredential.GetNetworkCredential().Password)"
$registry = Get-Credential -Message 'Reģistra lietotājs un marķieris'
kubectl -n $ns create secret docker-registry cnsindividualinventory-registry --docker-server="$registryServer" --docker-username="$($registry.UserName)" --docker-password="$($registry.GetNetworkCredential().Password)"
kubectl -n $ns apply -f .\cns.app.individualinventory.postgres.yaml
kubectl -n $ns rollout status statefulset/cnsindividualinventory-postgres --timeout=5m
kubectl -n $ns apply -f .\cns.app.individualinventory.yaml
kubectl -n $ns rollout status deployment/cnsindividualinventory --timeout=6m
```

PostgreSQL paroli nolasa tikai pirmajā startēšanas reizē. Vēlāk tā jāmaina gan datubāzē ar `ALTER ROLE`, gan abos `Secret`.

## 4. Pārbaudi darbību un atjaunini konfigurāciju

```powershell
kubectl -n $ns get pods -l app=cnsindividualinventory
kubectl -n $ns logs deployment/cnsindividualinventory --tail=100
```

Kad `READY` ir `1/1`, atver moduli HoP ar lietotāju, kuram piešķirta atbilstošā loma. Ja pods paliek `ContainerCreating` stāvoklī un `kubectl describe pod` rāda `FailedMount`, trūkst kāda no abiem `Secret`. Ja žurnālā ir `ApplicationSecret is not configured`, pārbaudi `hop-secrets-cnsindividualinventory` saturu. Ja pods startējas atkārtoti, pārbaudi datubāzes savienojumus un migrāciju kļūdas žurnālā. Ja tas darbojas, bet nav gatavs (`0/1`), pārbaudi Gateway pieejamību un moduļa reģistrāciju. Gatavības pārbaude pati par sevi neapstiprina Horizon datu pieejamību.

Pēc `Deployment` izmaiņām atkārto moduļa `kubectl apply -f` komandu, un tas pārstartēsies pats. Pēc `ConfigMap` vai tenantu `Secret` izmaiņām atkārto attiecīgo komandu un pārstartē moduli. Lai atjauninātu moduli uz jaunāko versiju, pietiek ar pārstartēšanu:

```powershell
kubectl -n $ns rollout restart deployment/cnsindividualinventory
kubectl -n $ns rollout status deployment/cnsindividualinventory --timeout=6m
```

Atjauninot no versijas `1.0.1`, vispirms izveido `hop-secrets-cnsindividualinventory`, tad pielieto jauno manifestu. Tenantu `Secret` nav jāmaina: tā saturs tagad tiek pieslēgts kā `/app/appsettings.Production.json`. Versijā `1.0.1` un vecākās noslēpumi vēl ir image, tāpēc klientiem piegādā tikai jaunāku versiju.

Manifests izmanto vienu repliku un `Recreate`, lai atjaunināšanas laikā divas moduļa instances vienlaikus nepildītu fona uzdevumus. Pārstartēšanas laikā modulis īslaicīgi nav pieejams.
