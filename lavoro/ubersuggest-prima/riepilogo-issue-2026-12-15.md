# Ubersuggest – magface.it – stato di partenza (15/12/2026)
Fonte: site_audit_status / seo_opportunities / site_audit_results (verificato). Ultimo crawl: 526 pagine, punteggio 61 (prima 60).
Salute: 490 ok, 28 bloccate, 5 reindirizzate, 3 rotte.

| Issue | Pagine |
|---|---|
| absent_h1_tags | 225 |
| title_short | 232 |
| title_long | 120 |
| have_title_duplicates | 56 |
| meta_description_empty | 135 |
| duplicate_meta_descriptions | 6 |
| content_count_words | 271 |
| time_load_high | 161 |
| response_code_4xx | 3 |
| page_allowed | 24 |
| seo_non_friendly_url (non nel prompt) | 86 |
| seo_friendly_url_relative_length_check (non nel prompt) | 30 |

## response_code_4xx (3) – verificato
Tre URL `/?angie_snippet=mymagface-pagespeed-{asset-surecart, header-cache-pagine-pubbliche, preload-hero-home}`, tutti 403.
Nota (dedotto): sono gli snippet di velocizzazione creati nei lavori precedenti; il tipo di contenuto Angie è pubblico e finisce in sitemap/link.

## duplicate_meta_descriptions (6) – verificato
/portal-register/ ("Join The Community First Name…"), /privacy-policy-2/ ("Privacy Policy"), /shop/ ("No products found.") e le versioni /en/.
Causa (dedotto): template AIOSEO con #post_content.

## page_allowed (24) – verificato
Tutte bloccate da header HTTP (X-Robots) tranne /es/categoria/prensa/pagina/2/ (meta tag).
- /mymagface/accedi/ + 5 varianti ?redirect_to=…
- /mymagface/{nuova-password, recupera-password, registrazione-academy, registrazione-licensing, registrazione-partner-tecnici}/ in IT
- le 3 registrazioni in EN, FR, DE, ES (12 URL)
- /es/categoria/prensa/pagina/2/
Valutazione: falso positivo atteso (pagine private volutamente bloccate).

## have_title_duplicates (56) – verificato sui dati
Il titolo identico compare in più lingue: la versione EN/FR/DE/ES ha ancora il titolo italiano o inglese non tradotto
(es. /de/nachricht/ = "News - MagFace" come /en/news/ e /news/; /de/kategorie/drucken/ = "Presse - MagFace" come /fr/categorie/presse/).
Gruppi: pagine tecniche (checkout, customer-dashboard, shop, portal-*, privacy-policy-2, thank-you), articolo Cersaie/Academy in IT-ES con titolo spagnolo,
pagine principali tradotte parzialmente (FAQ, Certifications, Licensing, Contacts, Applications, MagFace Academy, Concept House, myMAGFACE).
Cause (dedotto): titoli generati dal template `#post_title - MagFace` e non tradotti in Weglot; nelle pagine tecniche basta il noindex.

## GEO – brand_visibility_overview (verificato; report ancora in aggiornamento, pending_update = true)
- Visibilità MagFace 46,43% (+10,72): ChatGPT (openai) 64,29%, Google AI Overviews 53,85%, Gemini 40%.
- Share of voice 14,47%, sentiment 72/100 neutro-positivo, 0 negativi. 15 prompt, 196 risposte.
- "Bassi Group International" compare come brand separato (19 menzioni, visibilità 9,69%) + "Bassi Group International Srl" (5).
- Concorrenti citati: Planium 13, Lea Ceramiche 9, Marazzi 9, Granitech 8, MagneTile 6, GraviTile 5, DryTile 5, Fiandre 5. Nessuno monitorato.
- "Certified pacemaker-safe" citata da Gemini (2 menzioni) nel prompt "MagFace Bassi Group International".
- Prompt dove MagFace non compare (0%): "poser du grès cérame sans colle" (FR), "Feinsteinzeug ohne Kleber verlegen" (DE), "colocación en seco de gres porcelánico" e "colocar gres sin adhesivo" (ES).
- Prompt deboli: "come posare il gres porcellanato senza colla" (IT, 23%), "pose magnétique à sec carrelage" (FR, 21%), "magnetische Trockenverlegung Fliesen" (DE, 22%).
- brand_citations: vuoto (report in calcolo). Da ripetere.
