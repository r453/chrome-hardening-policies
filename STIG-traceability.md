# Chrome Linux -policyjen jäljitettävyys

Lähde: DISA STIG *Google Chrome Current Windows*, **V2R11** (2025-05-15).
Policyt: `10-stig.json` (vain STIG) ja `90-local.json` (paikalliset lisäykset).
Avaimet on järjestetty `10-stig.json`-tiedostossa V-numeron mukaan.

## STIG-vaatimukset

| V-ID | DTBC | Sev. | Policy | Arvo | Tila / huomio |
|---|---|---|---|---|---|
| V-221558 | DTBC-0001 | M | RemoteAccessHostFirewallTraversal | false | Toteutettu |
| V-221559 | DTBC-0002 | M | DefaultGeolocationSetting | 2 | Toteutettu |
| V-221561 | DTBC-0004 | M | DefaultPopupsSetting | 2 | Toteutettu |
| V-221562 | DTBC-0005 | M | ExtensionInstallBlocklist | ["*"] | Toteutettu |
| V-221563 | DTBC-0006 | L | ExtensionInstallAllowlist | [ghmbeld…bakde] | Toteutettu. Organisaation hyväksymä ID, tarkista ennen käyttöä |
| V-221564 | DTBC-0007 | M | DefaultSearchProviderName | DuckDuckGo | Toteutettu. Organisaation valinta |
| V-221565 | DTBC-0008 | M | DefaultSearchProviderSearchURL | https://duckduckgo.com/?q={searchTerms} | Toteutettu. HTTPS täyttää "salattu haku" -vaatimuksen |
| V-221566 | DTBC-0009 | M | DefaultSearchProviderEnabled | true | Toteutettu |
| V-221567 | DTBC-0011 | M | PasswordManagerEnabled | false | Toteutettu |
| V-221570 | DTBC-0017 | M | BackgroundModeEnabled | false | Toteutettu |
| V-221571 | DTBC-0020 | M | SyncDisabled | true | Toteutettu |
| V-221572 | DTBC-0021 | M | URLBlocklist | sis. "javascript://*" | Toteutettu. Listassa myös paikalliset lisäykset (ks. alla) |
| V-221573 | DTBC-0023 | M | CloudPrintProxyEnabled | false | **Ei sovelleta**: Cloud Print on lopetettu. Lisää tarvittaessa auditoijan vaatimuksesta |
| V-221574 | DTBC-0025 | M | NetworkPredictionOptions | 2 | Toteutettu |
| V-221575 | DTBC-0026 | M | MetricsReportingEnabled | false | Toteutettu |
| V-221576 | DTBC-0027 | M | SearchSuggestEnabled | false | Toteutettu |
| V-221577 | DTBC-0029 | M | ImportSavedPasswords | false | Toteutettu |
| V-221578 | DTBC-0030 | M | IncognitoModeAvailability | 1 | Toteutettu |
| V-221579 | DTBC-0037 | M | EnableOnlineRevocationChecks | true | Toteutettu |
| V-221580 | DTBC-0038 | M | SafeBrowsingProtectionLevel | 1 | Toteutettu. STIG sallii 1 tai 2 |
| V-221581 | DTBC-0039 | M | SavingBrowserHistoryDisabled | false | Toteutettu |
| V-221584 | DTBC-0050 | M | (ei policy) | – | **Prosessi**: tuettu Chrome-versio, hoidetaan päivityksillä (apt / kontti-image) |
| V-221586 | DTBC-0052 | M | AllowDeletingBrowserHistory | false | Toteutettu |
| V-221587 | DTBC-0053 | M | PromptForDownloadLocation | true | Toteutettu |
| V-221588 | DTBC-0055 | M | DownloadRestrictions | 2 | Toteutettu. STIG sallii 1, 2 tai 4 |
| V-221590 | DTBC-0057 | M | SafeBrowsingExtendedReportingEnabled | false | Toteutettu |
| V-221591 | DTBC-0058 | M | DefaultWebUsbGuardSetting | 2 | Toteutettu |
| V-221594 | DTBC-0063 | M | EnableMediaRouter | false | Toteutettu |
| V-221595 | DTBC-0064 | M | AutoplayAllowed | false | Toteutettu |
| V-221596 | DTBC-0065 | M | AutoplayAllowlist | – | **Ei sovelleta**: STIG-vaatimus on valinnainen |
| V-221597 | DTBC-0066 | M | UrlKeyedAnonymizedDataCollectionEnabled | false | Toteutettu |
| V-221598 | DTBC-0067 | M | WebRtcEventLogCollectionAllowed | false | Toteutettu |
| V-221599 | DTBC-0068 | L | DeveloperToolsAvailability | 2 | Toteutettu. Älä käytä kehittäjäkoneilla |
| V-226401 | DTBC-0069 | M | BrowserGuestModeEnabled | false | Toteutettu |
| V-226402 | DTBC-0070 | M | AutofillCreditCardEnabled | false | Toteutettu |
| V-226403 | DTBC-0071 | M | AutofillAddressEnabled | false | Toteutettu |
| V-226404 | DTBC-0072 | M | ImportAutofillFormData | false | Toteutettu |
| V-241787 | DTBC-0073 | M | DefaultWebBluetoothGuardSetting | 2 | Toteutettu |
| V-245538 | DTBC-0074 | M | QuicAllowed | false | Toteutettu |
| V-245539 | DTBC-0045 | M | DefaultCookiesSetting | 4 | Toteutettu. Evästeet vain istunnon ajan |
| V-275780 | DTBC-0075 | M | CreateThemesSettings | 2 | Toteutettu |
| V-275781 | DTBC-0076 | M | DevToolsGenAiSettings | 2 | Toteutettu |
| V-275782 | DTBC-0077 | M | GenAILocalFoundationalModelSettings | 1 | Toteutettu |
| V-275783 | DTBC-0078 | M | HelpMeWriteSettings | 2 | Toteutettu |
| V-275784 | DTBC-0079 | M | HistorySearchSettings | 2 | Toteutettu |
| V-275785 | DTBC-0080 | M | TabCompareSettings | 2 | Toteutettu |

## Paikalliset lisäykset (ei STIGissä)

| Policy | Arvo | Tiedosto | Perustelu |
|---|---|---|---|
| URLBlocklist (lisäkohdat) | "chrome://flags", "chrome://extensions-internals" | 10-stig.json | Sama policy kuin V-221572, joten pakko pitää samassa tiedostossa. Estää kokeellisten asetusten muuttamisen |
| BrowserSignin | 0 | 90-local.json | Estää Chrome-kirjautumisen (täydentää SyncDisabled) |
| HttpsOnlyMode | "force_enabled" | 90-local.json | Pakottaa HTTPS:n |
| BlockThirdPartyCookies | true | 90-local.json | Täydentää DefaultCookiesSetting-asetusta |
| DnsOverHttpsMode | "automatic" | 90-local.json | Tarkista vaikutus verkon DNS-suodatukseen |
| HomepageLocation | "https://yle.fi/uutiset" | 90-local.json | Pakotettu etusivu |
| HomepageIsNewTabPage | false | 90-local.json | Etusivu ei ole uuden välilehden sivu |
| ShowHomeButton | true | 90-local.json | Home-painike näkyviin |
| RestoreOnStartup | 4 | 90-local.json | Avaa määritetty sivu käynnistyksessä |
| RestoreOnStartupURLs | ["https://yle.fi/uutiset"] | 90-local.json | Käynnistyssivu |

## Huomioita

- Sama policy saa olla vain yhdessä tiedostossa (muuten käytös on määrittelemätön).
- Tarkista nimet ja arvot Chromen Enterprise-policylistasta ennen laajaa käyttöönottoa.
- Tarkista tila `chrome://policy`-sivulta (kaikkien pitää olla OK).
