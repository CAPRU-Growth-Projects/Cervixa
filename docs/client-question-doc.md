# Cervixa: client question doc

10 Nov 2026 · Daniel

Contents: 1. Questions · 2. Brand research · 3. Best practices · 4. Competitors per country

# 1. Questions for Cervixa

The most urgent questions are the product price and margin, and who owns the Meta card. We need both before launch on 17 Nov 2026. Questions the brief already answers are left out.

## Strategy

| Question | Why we ask | Decision it unlocks |
| :-: | :-: | :-: |
| What is the price, average order value and gross margin per pillow? | 80 sales on €1,000 means about €12.50 per sale; we can't tell if that is profitable without margin | ROAS target and maximum cost per sale |
| Does the 80 sales goal count all store sales, or only sales from paid ads? | Meta claims sales differently from the store | How we measure the goal |
| Is the annual goal 960 sales (80 × 12)? | The brief said 1,800 before the goal changed | Annual plan |
| What promotions are planned for Black Friday (27 Nov 2026), Christmas and January? | Launch falls 10 days before Black Friday | Budget timing and offers in ads |
| Is the store in Portuguese, and are price, shipping cost and delivery time the same in Portugal? | Ads in Portugal only work if the store page converts there | How much budget Portugal can take |
| Can you share 3 to 6 months of Meta results (CSV)? | Gives a starting point | First budget split and what to keep or pause |
| Who approves a budget increase, and how fast? | Profitable weeks can scale | Scaling rule |
| What would make you start TikTok, and with what budget? | TikTok is possible but not planned | Phase 2 timing |

## Creative

| Question | Why we ask | Decision it unlocks |
| :-: | :-: | :-: |
| How many new ads can Ornella deliver a month, by format? | No set turnaround today | How many tests per month |
| Do you have rights to reels you adapt from others, or do you film your own? | Copying reels without rights is a legal and account risk | Which creatives we can run |
| Can Daniel see the full creative library and past ads? | Past results guide comments | First review |
| Will you adopt a naming convention for new ads from launch? | Ads aren't tagged today | Ad-level reporting |

## Analytics

| Question | Why we ask | Decision it unlocks |
| :-: | :-: | :-: |
| Which store platform do you use, and how are the Meta Pixel and Conversions API connected? | Server-side tracking recovers sales the browser misses | Whether tracking needs fixing before launch |
| Does the Purchase event send the order value, and is the domain verified? | Without value, ROAS can't be reported | ROAS reporting |
| Can Daniel get a weekly order export from the store? | Store orders are the source of truth | Reconciling Meta against real sales |
| Which attribution setting does the Meta account use? | Changes how many sales Meta reports | How numbers are labelled |
| Do you use UTMs or Google Analytics? | A second view of sales by source | Cross-check method |

## Payments

| Question | Why we ask | Decision it unlocks |
| :-: | :-: | :-: |
| Who owns the Meta credit card, and who fixes a declined payment? | A failed card stops all ads | Payment owner and backup in the SOW |
| Is there an account spending limit, and is the business verified in Meta? | Limits can pause delivery mid-month | Whether limits need raising |
| Do you need invoices from Meta for accounting? | Card or invoicing affects setup | Billing setup |

# 2. Brand research

As of 10 Nov 2026, from Cervixa's store pages.

Cervixa Sleep is a Spanish brand on a Shopify store that sells seven sleep products. The cervical pillow costs €36.99, so the €12.50 cost-per-sale target works out to about 3.0 revenue ROAS (estimate, one unit per order, VAT included). Five issues on the store should be fixed before Meta spend starts on 17 Nov 2026.

## Fix before launch

| Issue | What we saw | Why it matters for Meta |
| :-: | :-: | :-: |
| Stock shows two ways | Product page: "Solo quedan 10 unidades"; homepage card for the same pillow: "Agotado" | Ads sending traffic to a sold-out product waste budget |
| No social accounts linked | Footer social icons link to "#"; no Instagram, Facebook or TikTok handle found | Meta ads run from a Facebook Page and Instagram account; an empty profile lowers trust when people check the brand |
| No Portuguese store | Site is Spanish only. A separate "Mariposa PT" listing at €39.99 is sold out | Ads in Portugal would land on a Spanish page, so Portugal may convert poorly |
| Product naming | Page heading says "Almohada Cervical Mariposa", title says "Almohada Cervical Viscoelástica", SKU says "PACK-ALMOHADA-MELATONINA" | Confuses which product is advertised and breaks a product catalog if we use one |
| Health claims | See the section below | Ads can be rejected, and Spanish rules restrict some wording |

## Offer

| Item | Cervixa |
| :-: | :-: |
| Hero product | Cervixa cervical pillow, memory foam, €36.99, one variant, no bundle |
| Other pillows | Mariposa €59.99 (sold out); Mariposa PT €39.99 (sold out) |
| Other products | Gel cushion €25.99 (sold out), leg pillow, nasal dilator, acupressure mat, sleep supplement |
| Shipping | Free, 24 to 48 hours |
| Returns and guarantee | 14 days, unused and in original packaging; 14-day refund guarantee |
| Payment | Klarna instalments; cash on delivery (€5 charge if not collected) |
| Reviews | 4.8 out of 5 from 250 verified reviews |

Competitors such as Mash and Tempur offer 3-year warranties (see Competitors), so a 14-day guarantee is a weak point. A longer trial, a 2-pack or a pillow plus cushion bundle would raise order value and let Meta pay more per sale.

## Voice and look

- **Tone:** direct, informal ("tú"), reassuring and health-led, with scarcity and promotions ("¡Stock limitado!", "Black Friday Early Access").
- **Promise:** "La almohada que corrige tu postura mientras duermes."
- **Story:** "Somos un equipo español"; no founder or company named.
- **Visual identity:** not readable from the page text. We need the brand guidelines (logo, colours, fonts) to build the report templates.

## Health claims

Several store claims should not be used in ads as written. Spain's [Real Decreto 1907/1996](https://www.boe.es/eli/es/rd/1996/08/02/1907/con) restricts health claims for non-medical products, and Meta rejects ads that create negative self-perception. This is not legal advice; Cervixa should check final wording with a lawyer.

| Store claim | Issue | Safer ad wording (to test) |
| :-: | :-: | :-: |
| "Alivia el dolor", "Alivia tensión y presión cervical" | Art. 4.4 bans promising certain relief; Art. 4.16 bans therapeutic effects without recognised evidence | "Diseñada para apoyar el cuello mientras duermes" |
| "Corrige tu postura", "reduce los ronquidos" | Claims to correct a body function fall in the law's scope (Art. 1.1) and need evidence (Art. 4.16) | "Mantiene cuello y hombros alineados" |
| "Recomendado por fisioterapeutas", "por especialistas del sueño" | Art. 4.7 and 5.1 ban health-professional endorsements used to sell | Customer reviews (4.8 from 250) instead |
| Ad copy like "¿Te duele el cuello?" | Meta's [personal health policy](https://transparency.meta.com/policies/ad-standards/objectionable-content/personal-health-and-appearance) and personal attributes rules restrict implying the viewer's condition | "Para quienes se despiertan con el cuello cargado" |

Sources: [Cervixa product page](https://myverostore.com/products/cervixa-almohada-cervical), [Cervixa Sleep homepage](https://myverostore.com/), [About page](https://myverostore.com/pages/acerca-de-nosotros)

# 3. Best practices: single-product DTC e-commerce

For a store selling one product, sales tracking is the most important part of the setup. Meta and TikTok both recommend sending each sale from the browser and from the server, with the order value. The checklist below is what Daniel will verify before 17 Nov 2026.

## Funnel events

- Track View content, Add to cart and Purchase as standard events. Send product ID, quantity, currency (EUR) and value on each ([TikTok guide](https://www.relevantaudience.com/tiktok-ads/tiktok-pixel-guide/)).
- Purchase must carry the real order value in a valid currency, never zero. Send one event per order, not one per item ([Meta setup guide](https://developers.facebook.com/docs/marketing-api/best-practices/omni-optimal-setup-guide)).
- Don't fire one event for two different actions, and don't install a pixel twice, such as a store plugin plus manual code ([TikTok guide](https://www.relevantaudience.com/tiktok-ads/tiktok-pixel-guide/)).

## Meta measurement

- Run the Conversions API alongside the Meta Pixel and send the same events through both ([Meta best practices](https://developers.facebook.com/documentation/ads-commerce/conversions-api/best-practices)).
- Give both copies the same event name and event ID, so Meta counts each sale once.
- Send events in real time, and check the setup with the Test Events tool and the Event Match Quality score (out of 10) in Events Manager.

## TikTok measurement (when it starts)

- Pair the TikTok Pixel with the Events API, using one event ID per action through both, so TikTok removes duplicates ([TikTok guide](https://www.relevantaudience.com/tiktok-ads/tiktok-pixel-guide/)).
- Hash customer details used for matching, and respect cookie consent.
- Use Test Events and Pixel Helper to check each step fires once.

## Buying on Meta at Cervixa's budget

Cervixa's budget can support only one ad set, so the account should be as simple as possible. €1,000 a month is about €230 a week. At €12.50 per sale, that buys about 18 purchases a week.

| Topic | Recommendation for Cervixa | Why |
| :-: | :-: | :-: |
| Structure | One sales campaign with one ad set covering Spain and Portugal, broad audience | Meta's guidance is about 50 optimisation events per ad set in the 7 days after the last significant edit to exit learning ([Lebesgue](https://lebesgue.io/blog/facebook-ads-learning-phase/)). Meta reported ad sets below about 50 weekly conversions cost about 28% more per purchase ([PPC Land](https://ppc.land/meta-says-ad-sets-under-50-weekly-conversions-cost-28-more-per-purchase/)). At 18 a week, one ad set will already show Learning Limited; splitting makes it worse |
| Campaign type | Test an Advantage+ sales campaign against one manual campaign only if budget allows later; start with one | Advantage+ sales uses country-level targeting, no placement choice and up to 50 ads per ad set ([Birch](https://bir.ch/blog/advantage-plus-sales-campaigns-guide)) |
| Optimisation event | Purchase. Switch to Add to cart only if purchases stay too few for delivery to stabilise | The goal is sales; Add to cart buys volume but weaker intent |
| Country split | Let Meta allocate between Spain and Portugal; report by country weekly | Matches Daniel's rule that budget goes where it is profitable, and keeps volume in one ad set |
| Budget changes | Change budget by 20% or less at a time, a few days apart | Increases above 20%, and edits to targeting, placements, optimisation event or ads, restart learning ([Lebesgue](https://lebesgue.io/blog/facebook-ads-learning-phase/)) |
| Testing | Judge creative on cost per purchase and early signals (click-through rate, add to carts), not on 50 conversions per ad | 50 is an ad set threshold for learning, not a rule per creative ([RocketShip HQ](https://www.rocketshiphq.com/50-conversions-per-week-meta-learning-phase/)) |
| Creative | Mostly vertical Reels; a strong hook in the first seconds; music or voiceover; several different concepts live at once | Meta says great Reels "nail the hook within the first few seconds", that Reels with music or voiceover showed up to 13% higher incremental conversions, and calls creative diversification foundational ([Social Media Today](https://www.socialmediatoday.com/news/meta-shares-tips-on-reels-hooks-creative-diversification-in-ads-and-threa/808182/)). Matches Cervixa's own data that reels beat statics |
| Attribution | Keep the default 7-day click, 1-day view. Compare against store orders weekly | Default and options per [Jon Loomer](https://www.jonloomer.com/meta-ads-attribution-setting-a-complete-guide/); 1-day engaged-view counts video viewers of 10+ seconds who buy within a day |
| Claims | Use review-led and comfort-led copy, not pain-relief or doctor-endorsed claims | See Health claims in Brand research |
| Launch timing | Launch on 17 Nov without major edits until after Black Friday (27 Nov 2026) | Edits in the first 10 days would restart learning just before the peak |

We haven't reviewed what competitors run in the Meta Ad Library yet. That check needs a browser session.

## Sources

- [Meta: Conversions API best practices](https://developers.facebook.com/documentation/ads-commerce/conversions-api/best-practices)
- [Meta: technical setup guide](https://developers.facebook.com/docs/marketing-api/best-practices/omni-optimal-setup-guide)
- [Relevant Audience: TikTok Pixel and Events API guide](https://www.relevantaudience.com/tiktok-ads/tiktok-pixel-guide/)
- [Lebesgue: Facebook ads learning phase](https://lebesgue.io/blog/facebook-ads-learning-phase/) (vendor blog)
- [PPC Land: Meta on ad sets under 50 weekly conversions](https://ppc.land/meta-says-ad-sets-under-50-weekly-conversions-cost-28-more-per-purchase/), 25 Oct 2026
- [RocketShip HQ: 50 conversions per week](https://www.rocketshiphq.com/50-conversions-per-week-meta-learning-phase/) (agency view)
- [Birch: Advantage+ sales campaigns guide](https://bir.ch/blog/advantage-plus-sales-campaigns-guide) (vendor blog)
- [Social Media Today: Meta tips on Reels hooks and creative diversification](https://www.socialmediatoday.com/news/meta-shares-tips-on-reels-hooks-creative-diversification-in-ads-and-threa/808182/), 17 Dec 2025
- [Jon Loomer: Meta attribution setting guide](https://www.jonloomer.com/meta-ads-attribution-setting-a-complete-guide/)

# 4. Competitors per country

Cervical pillows in Spain sell from about €15 to €160. Most are sold through Amazon and bedding retailers rather than single-product brands like Cervixa. Prices were checked on 10 Nov 2026. We haven't checked which brands advertise on Meta or TikTok yet; that needs the Meta Ad Library and TikTok Creative Center.

## Spain

| Brand and product | Price (€) | Where sold | Positioning |
| :-: | :-: | :-: | :-: |
| [Tempur Cervical](https://lacasasibarita.es/descanso/almohadas/cervicales/) | 161.61 | Amazon | Premium; 3-year warranty |
| [Mash Ergovisco](https://www.colchonexpres.com/almohada-cervical-viscoelastica-mash-ergovisco.html) | 105.95 | Colchón Exprés | Memory foam, for neck pain, made in Spain, 3-year warranty, free shipping on the mainland |
| [Pikolin Memory Gel](https://lacasasibarita.es/descanso/almohadas/cervicales/) | 85.00 (from 39.92 per [El Español](https://www.elespanol.com/imprescindibles/20260724/almohada-comprar/1003744332360_0.html)) | Amazon | Memory gel, all sleep positions |
| [Liroon Cervical](https://lacasasibarita.es/descanso/almohadas/cervicales/) | 70.00 | Liroon's own site | Visco-carbon, all positions; the closest to a direct-to-consumer model |
| [Velfont Viscofresh](https://lacasasibarita.es/descanso/almohadas/cervicales/) | 66.00 | Amazon | Perforated memory foam, cooling cover |
| [HOMCA Cervical](https://lacasasibarita.es/descanso/almohadas/cervicales/) | 45.99 | Amazon | Budget |
| [BedStory Cervical](https://lacasasibarita.es/descanso/almohadas/cervicales/) | 34.86 | Amazon | Adjustable height, side and stomach sleepers |
| [JYSK Wellpur Kvina](https://jysk.es/dormitorio/almohadas/almohadas-de-espuma-viscoelastica/almohada-cervical-viscoelastica-30x50x10-7-wellpur-kvina) | 15.00 (sale; normally 39.99) | JYSK | Contour shape, side and back sleepers; out of stock |

Marketplace sellers also undercut on price, for example [BELLARO's 2-in-1 cervical pillow](https://www.leroymerlin.es/productos/almohada-cervical-ergonomica-viscoelastica-cojin-ortopedico-2-en-1-para-dormir-funda-lavable-78282868.html) at €26.42 on the Leroy Merlin marketplace. At €36.99, Cervixa sits between budget Amazon pillows (€35 to €46) and the known brands (€66 to €162). Its edge is fast free shipping, Klarna and 250 reviews; its weak point is a 14-day guarantee against 3-year warranties from Mash and Tempur.

## Portugal

Portugal has few online sellers of cervical sleep pillows, and none we found is a single-product brand like Cervixa. Most sell through the Continente supermarket chain or foreign online shops. Two Continente prices couldn't be read from here.

| Brand and product | Price (€) | Where sold | Positioning |
| :-: | :-: | :-: | :-: |
| [Pharmastyl' cervical pillow (Oxypharm)](https://www.soin-et-nature.com/pt/26245-pharmaouest-pharmastyl-almofada-cervical.html) | 52.09 | Soin et Nature, a French online pharmacy; ships in 5 to 7 working days | Memory foam; for neck pain and cervical arthrosis; advises seeing a health professional |
| [Kasa cervical memory foam pillow](https://www.continente.pt/produto/almofada-62x37x144cm-cervical-viscoelastica-kasa-8710821.html) | Not read | Continente | Continente's own home brand |
| [Molaflex Viscogel](https://www.continente.pt/produto/almofada-viscogel-molaflex-molaflex-5316645.html) | Not read | Continente | Portuguese bedding brand; not confirmed as a cervical pillow |
| [InnovaGoods Conforti](https://artplanet.pt/produto/almofada-cervical-viscoelastica-com-contorno-ergonomico-conforti-innovagoods) | Not shown | Art Planet | Memory foam contour, breathable, removable cover |

Worten.pt also lists marketplace cervical pillows, but its pages didn't load from here. A Portuguese-language Cervixa page with fast delivery would face little direct competition, but that's our reading of thin data, not a market measure.

## Sources

- [La Casa Sibarita: best cervical pillows](https://lacasasibarita.es/descanso/almohadas/cervicales/), prices checked 10 Nov 2026
- [El Español: best pillows of 2026](https://www.elespanol.com/imprescindibles/20260724/almohada-comprar/1003744332360_0.html)
- Product pages linked in the tables, opened 10 Nov 2026
