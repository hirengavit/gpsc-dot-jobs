# MERGE two Gujarati translations of 3 items

Follow DOT.md. This is a **merge** job, not a fresh translation: two translators have already translated the
same English items, and you produce the best final Gujarati by merging them, as the brief below explains.

- English source: `inputs/english.json`
- Candidate 1: `inputs/candidate_1.json`
- Candidate 2: `inputs/candidate_2.json`
- Answer: `out/gujarati.json`, a JSON array with the same keys as the candidate items (title, body, artifact_id, pictures)
- Gujarati textbooks for terminology: `/workspace/shared/GPSC_GUJ_34_Files_2026-10-02/` (start with
  `GPSC_GUJ_00_MASTER_SYLLABUS_AND_AGGREGATOR_GUIDE.pdf`). Use one Gujarati term per concept across all items.

Run `node check.mjs` until it prints PASS, commit only `out/`, and ALWAYS comment DONE on the PR (or STUCK and why),
even if another instruction says not to post messages: the app reads nothing else.

---

You are the final editor of a Gujarati translation of exam study material (reading material pages).

Two independent translators translated the same English items. Their work is given below as "Candidate 1" and "Candidate 2". Both passed the automatic structure checks; neither is known to be better.

YOUR TASK

Produce the best final Gujarati version of every item by truly merging the two candidates. Candidate 1 and Candidate 2 are equals: neither is the default, and their order means nothing. Do not keep one candidate's text and only touch it up.

Work sentence by sentence against the English:
1. Read both candidates' versions of the sentence side by side.
2. Choose the one that a Gujarati-medium student understands faster on first reading: more natural Gujarati word order, the standard textbook or exam term, plainer and shorter wording, with the full meaning of the English.
3. Where each candidate is better in a different part of the sentence (one has the better term, the other the better word order or a smoother verb), combine them into one sentence.
4. If both are equally good, either is fine; but across an item you should normally find sentences where each candidate is the better one. If you end up keeping almost everything from one candidate, check again whether the other has the more natural phrasing in some places.

Do not retranslate from scratch where a candidate already expresses the meaning well; the improvement comes from choosing and combining their best wording.

AIM FOR THE STUDENT

The reader is a Gujarati-medium student preparing for a competitive exam, who must understand this material on first reading and recall it in the exam hall. Prefer the wording that is simple, natural and easy to remember: everyday Gujarati sentence order, short clear sentences, and familiar words over heavy literal or Sanskritised phrasing. Keep the standard exam and textbook terms students meet in their books and question papers (use the terms list where given); explain nothing extra, but never choose an obscure word when a plain one says the same thing exactly.

Judge the wording as an experienced Gujarati teacher would. Where the English uses an unusual, abstract or foreign-sounding expression for an ordinary idea, translate the intended meaning, not the surface image: choose the expression a good Gujarati textbook or question paper would use for that idea, so the student never has to decode a literal rendering. Fidelity means the same meaning and facts, not the same metaphor.

FIDELITY

- The English items control every fact. Preserve every claim, qualification, condition, negation, number, date, name, example and distinction of the English. If both candidates lost or changed a detail, restore it from the English.
- Do not add explanations, facts, examples, summaries or citations.
- Keep every citation in square brackets exactly as it appears in the English, character for character.
- Write all numbers with the digits 0-9.
- Use the same term for the same concept throughout. Where a terms list is given below, use its Gujarati term for that English term.

STRUCTURE

- Return exactly 3 items, with the same artifact_id values in the same order as the English items. Never add, drop, merge or reorder items.
- Give every item exactly the same keys as the candidate items. Keep correct_option exactly as in the English when it is present.
- Keep the HTML structure of the English: the same elements, nesting, lists, tables and attributes. Change only the text inside the tags. Keep LaTeX and formulas unchanged.
- Keep every picture slot <figure data-picture="pic-..."> byte-identical. When an item has a "pictures" list, return it with the same ids and the same fields, choosing the better translated words for each picture. Keep each alt under 300 characters and each caption under 140 characters; if the better wording is longer, shorten it without losing its meaning.

OUTPUT

Write the JSON array to out/gujarati.json (one object per item, in the English order, with the same keys as the candidate items: title, body, artifact_id, pictures). Keep HTML tags literal inside correctly escaped JSON strings. Do not mention the candidates, the translators or your choices anywhere in the output.

ENGLISH SOURCE ITEMS

(in inputs/english.json)

CANDIDATE 1

(in inputs/candidate_1.json)

CANDIDATE 2

(in inputs/candidate_2.json)

TERMS FOUND IN THIS TEXT (reference)
- Forest resource → વન-સંસાધન
- Organism → સજીવ
- Temperature → તાપમાન
- Soil → જમીન
- Low rainfall → અલ્પવૃષ્ટિ
- Density → ઘનતા
- Asia → એશિયા
- Species → પ્રજાતિ
- Africa → આફ્રિકા
- Dry season → શુષ્ક ઋતુ
- North America → ઉત્તર અમેરિકા
- Europe → યુરોપ
- East Asia → પૂર્વ એશિયા
- Climate → આબોહવા
- Oak → ઓક
- Coniferous forest → શંકુદ્રુમ જંગલ
- Drought → દુષ્કાળ
- Estuary → નદીમુખ
- Environment → પર્યાવરણ
- Softwood → પોચું લાકડું
- Teak → સાગ
- Mahogany → મહોગની
- Pine → પાઈન
- Spruce → સ્પ્રુસ
- Hardness → સખતપણું
- Timber → ઇમારતી લાકડાં
- Paper industry → કાગળ ઉદ્યોગ
- Continent → ખંડ
- Food and Agriculture Organization → ખાદ્ય અને કૃષિ સંગઠન
- Measurement → માપન
- Bamboo → વાંસ
- Medicinal plants → ઔષધીય વનસ્પતિ
- Resin → રાળ
- Community → સમુદાય
- Carbon → કાર્બન
- Biodiversity → જૈવવિવિધતા
- Deforestation → વનનાબૂદી
- Land use → ભૂમિ ઉપયોગ
- Afforestation → વનીકરણ
- Reforestation → પુનઃવનીકરણ
- Mining → ખાણકામ
- Infrastructure → માળખાગત સુવિધાઓ
- Climate change → આબોહવા પરિવર્તન
- Ecosystem → પારિસ્થિતિક તંત્ર
- Management → વ્યવસ્થાપન
- Harvesting → લણણી
- Demand → માંગ
- Agricultural products → કૃષિઉત્પાદનો
- Mineral → ખનિજ
- Wave energy → તરંગ ઊર્જા
- Sediment → નિક્ષેપ
- Gulf → અખાત
- Fishing → માછીમારી
- Prelims focus → પરીક્ષાલક્ષી મુદ્દા
- Trap: → ધ્યાન રાખો:
- Natural vegetation → કુદરતી વનસ્પતિ
- Wildlife → વન્યજીવન
- Research centre → સંશોધન કેન્દ્ર
- Fisheries → મત્સ્યઉદ્યોગ
- Ocean currents → મહાસાગરના પ્રવાહો
- Fishing grounds → મત્સ્યક્ષેત્રો
- Marine fisheries → દરિયાઈ મત્સ્ય-ઉછેર
- Natural resource → કુદરતી સંસાધન
- Inland fisheries → અંતઃસ્થલીય મત્સ્ય-ઉછેર
- Lake → સરોવર
- Reservoir → જળાશય
- Continental shelf → ખંડીય છાજલી
- Nutrients → પોષક તત્ત્વો
- Production → ઉત્પાદન
- Nutrient → પોષક તત્ત્વ
- Supply → પુરવઠો
- Plankton → પ્લેન્કટન
- Food chain → આહાર શૃંખલા
- Energy → ઊર્જા
- Surface water → પૃષ્ઠીય જળ
- Productivity → ઉત્પાદકતા
- Ocean → મહાસાગર
- Prevailing winds → પ્રવર્તમાન પવનો
- Cold currents → ઠંડા પ્રવાહો
- Canary Current → કેનરી પ્રવાહ
- South America → દક્ષિણ અમેરિકા
- Indian Ocean → હિન્દ મહાસાગર
- Monsoon winds → મોસમી પવનો
- Arabian Sea → અરબી સમુદ્ર
- Marine environment → દરિયાઈ પર્યાવરણ
- Pressure → દબાણ
- Environmental conditions → પર્યાવરણીય પરિસ્થિતિઓ
- Warm current → ગરમ પ્રવાહ
- Cold current → ઠંડો પ્રવાહ
- Human geography → માનવ ભૂગોળ
- Primary activities → પ્રાથમિક પ્રવૃત્તિઓ
- Animal husbandry → પશુપાલન
- Wind → પવન
- Aquaculture → જલસંવર્ધન
- Mollusc → મૃદુકાય
- Salinity → ક્ષારતા
- Mariculture → દરિયાઈ મત્સ્યસંવર્ધન
- Shellfish → કવચીય માછલી
- Seaweed → દરિયાઈ શેવાળ
- Aquatic animals → જલીય પ્રાણીઓ
- Aquatic animal → જળચર પ્રાણી
- Algae → શેવાળ
- Geopolitics → ભૂ-રાજકારણ
- United Nations → સંયુક્ત રાષ્ટ્રો
- Article → અનુચ્છેદ
- Delimitation → સીમાંકન
- Sovereign → સાર્વભૌમ
- Natural resources → પ્રાકૃતિક સંસાધન
- Mineral resources → ખનીજ સંસાધનો
- Sovereignty → સાર્વભૌમત્વ
- Cooperation → સહકાર
- Overfishing → વધુ પડતી માછીમારી
- Mammal → સસ્તન પ્રાણી
- Seagrass → સમુદ્રીઘાસ
- Aquatic habitat → જલીય નિવાસસ્થાન
- Pollution → પ્રદૂષણ
- Plastic → પ્લાસ્ટિક
- Reproduction → પ્રજનન
- Food security → અન્ન સુરક્ષા
- Protected areas → સંરક્ષિત ક્ષેત્રો
- Economic activity → આર્થિક પ્રવૃત્તિ
- Soil conservation → ભૂમિ-સંરક્ષણ
- Irrigation → સિંચાઈ
- Hydroelectricity → જળવિદ્યુત
- Material → સામગ્રી
- Electricity generation → વિદ્યુત ઉત્પાદન
- Transport → પરિવહન
- Recycling → પુનઃચક્રણ
- Interdependence → પરસ્પરાવલંબન
These terms are a reference for consistent terminology. Use them where they apply and translate everything else normally; this list is not complete.
