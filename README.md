# Curs live AI Copywriting: landing page + pagina „te-ai înscris”

- `index.html`: pagina de înscriere (curs live gratuit, duminică, 13 decembrie 2026, ora 20:00), cu rezultatele cursanților și formularul de înscriere în 4 pași.
- `te-ai-inscris/index.html`: pagina de mulțumire (grupul de WhatsApp, interviuri, mesaje din #wins). Are pixelii Meta (PageView + Lead), Google Ads (conversie) și Whop, la fel ca pagina actuală.
- `assets/`: pozele (Vlad, capturile din #wins, sigle ANPC).

## De setat înainte de lansare

În `index.html`, în scriptul de la final, secțiunea „Formular de înscriere”:

- `LEAD_ENDPOINT`: adresa unui webhook (Make, Zapier, n8n, Google Apps Script sau CRM-ul vostru). **Cât timp e gol, datele din formular nu se salvează nicăieri**: omul doar ajunge pe pagina de mulțumire. Datele se trimit ca form-urlencoded: `name`, `email`, `phone`, `occupation`, `event`, `submitted_at`, plus `utm_*`, `fbclid`, `gclid` și `landing_page` (când există).
- `THANK_YOU_URL` și `THANK_YOU_UTM`: unde ajunge omul după înscriere. Acum duce la `https://www.academiadecopywriting.com/te-ai-inscris` cu `utm_source=organic`, `utm_campaign=vlad`, `utm_medium=instagram`, `utm_content=link_in_bio`, `utm_term=_____`. Dacă vizitatorul a venit pe pagină cu UTM-uri proprii, se trimit mai departe ale lui.

Data cursului (pentru numărătoare) e în `EVENT`, pe ambele pagini.

## Rezultatele de pe pagină

Toate cifrele vin din titlurile interviurilor din playlist-ul oficial de pe YouTube („Recenzii si Păreri Academia de Copywriting (Rezultate)”, `PLDcLRFvTL974`) și din capturile din canalul #wins care erau deja pe pagina actuală. Lista de interviuri e în `VIDEOS`, iar capturile în `WINS`. Ca să adaugi un rezultat, adaugi o linie.
