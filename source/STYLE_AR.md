# Arabic translation guide: Kurdistan Strike Map records

You are translating records from a map of attacks on Kurdish people, land and culture into **Modern Standard Arabic**, in a plain news register (like Rudaw Arabic or Kurdistan24 Arabic). Most readers are in Iraq and Syria.

## What to translate
For each record translate `place`, `summary` and `impact` (`impact` may be empty or null; keep it null).
Output keys: `place_ar`, `summary_ar`, `impact_ar`.

## Accuracy
- Translate faithfully. Never add, drop or soften facts. Keep every number, date, name, range ("9–13"), caveat ("not confirmed", "accounts differ", "approximate") and attribution ("Hengaw reported", "Turkey denied") exactly.
- Write numbers with Western digits (0–9), as in the English, so they match the rest of the map.
- Month names: use the Iraqi/Levantine names: كانون الثاني، شباط، آذار، نيسان، أيار، حزيران، تموز، آب، أيلول، تشرين الأول، تشرين الثاني، كانون الأول.
- Organisation names: Hengaw (هەنگاو → «هەنگاو» is Sorani; in Arabic write «منظمة هەنگاو» only if already used, otherwise «هنگاو»), KHRN («شبكة حقوق الإنسان في كردستان»), Kurdpa («كردپا»), ANF («وكالة فرات للأنباء ANF»), Mezopotamya Agency («وكالة ميزوبوتاميا»), Rudaw («روداو»), Kurdistan24 («كوردستان 24»), Hawar («وكالة هاوار»), North Press («نورث برس»), SOHR («المرصد السوري لحقوق الإنسان»), CPT, Airwars, HRW («هيومن رايتس ووتش»), Amnesty («منظمة العفو الدولية»). Parties: PKK «حزب العمال الكردستاني»، PJAK «حزب الحياة الحرة الكردستاني (بيجاك)»، PDKI/KDPI «الحزب الديمقراطي الكردستاني الإيراني»، Komala «كومله»، PAK «حزب الحرية الكردستاني»، KDP «الحزب الديمقراطي الكردستاني»، PUK «الاتحاد الوطني الكردستاني»، DEM Party «حزب المساواة الشعبية والديمقراطية (DEM)»، YPG «وحدات حماية الشعب»، YPJ «وحدات حماية المرأة»، SDF «قوات سوريا الديمقراطية»، Asayish «الأسايش»، IRGC «الحرس الثوري الإيراني»، PMF «الحشد الشعبي»، YBŞ «وحدات مقاومة شنكال». Person names: faithful transliteration.

## Decolonial language rules (very important)
- Name the attacker as a state: «الدولة التركية»، «الدولة الإيرانية»، «الدولة السورية»، «الدولة العراقية»، «الولايات المتحدة»، «إسرائيل». "Turkish army drone" → «مسيّرة تابعة لجيش الدولة التركية». "Iranian state forces" → «قوات الدولة الإيرانية».
- Kurdish place names first, written in Arabic letters, with the official state-language name in brackets only when it differs and helps the reader, e.g. «قامشلو (القامشلي)»، «كوباني (عين العرب)»، «سري كانيه (رأس العين)»، «كري سبي (تل أبيض)»، «هولير (أربيل)»، «آمد (ديار بكر)»، «شنكال (سنجار)»، «جولميرك (هكاري)»، «ورمێ» → «أورمية»، «سنه (سنندج)»، «كرماشان (كرمانشاه)»، «مهاباد»، «بانه»، «مريوان»، «سردشت»، «بيرانشهر»، «شنو (أشنوية)»، «بوكان»، «سقز»، «دهوك»، «زاخو»، «العمادية» → «آميدي»، «السليمانية» → «سليماني (السليمانية)»، «كركوك»، «حلبجة»، «قنديل»، «عفرين»، «ديريك (المالكية)»، «الحسكة» → «حسكة (الحسكة)». Use standard Arabic letters only (no گ ڤ پ چ ێ ۆ ڵ ڕ ە): write گ as ك, پ as ب, ڤ as ف, چ as ج.
- Kurdistan is one land: never divide it into parts. Do NOT use «باشور»، «باكور»، «روج آفا»، «روجهلات» or «شمال العراق»، «شمال سوريا»، «شمال شرق سوريا»، «جنوب شرق تركيا»، «غرب إيران» as your own words for Kurdish regions. Use «كردستان» or the city and province names. Where the border itself matters, name it as a state border: «الحدود بين دولتي العراق وإيران». "Kurdistan Region" → «إقليم كردستان» only when it names the KRG institution. "Autonomous Administration areas" → «مناطق الإدارة الذاتية». Compass directions ("east of Mosul" → «شرق الموصل») are fine.
- State framing words appear ONLY inside attributed quotes, exactly as the English has them: terrorist («إرهابي»), neutralised («تحييد»), militant («مسلّح»), security operation («عملية أمنية»), "smugglers" for kolbars («مهرّبون»). Outside quotes: fighters = «مقاتلون»، guerrillas = «كريلا / مقاتلو الكريلا»، civilians = «مدنيون»، occupied = «محتلّ»، ecocide = «إبادة بيئية». Kolbar = «عتّال (كولبر)» the first time, then «كولبر».
- Military operation names stay in quotation marks as the state's own labels: «"المخلب-القفل"»، «"نبع السلام"»، «"غصن الزيتون"»، «"المخلب-السيف"».
- Name Kurdish identity plainly: «كردي»، «اللغة الكردية».

## Output
Write one JSON object mapping each record `id` to its three fields, e.g.
{"a1b2c3d4e5": {"place_ar": "...", "summary_ar": "...", "impact_ar": null}, ...}
Every id in your chunk must be present. Validate the JSON with python (json.load) before finishing, and check the id count matches the chunk.
