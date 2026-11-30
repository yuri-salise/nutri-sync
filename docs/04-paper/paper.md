# NutriSync-RAG: Table-Grounded Meal Nutrition Estimation for Filipino and American Foods with Activity-Adjusted Targets

Author: Yuri D. Salise
Affiliation: Bachelor of Science in Information Technology (BSIT 4A), ITSD 85
School: Central Mindanao University, Maramag, Bukidnon, Philippines

## Abstract

Athletes who track their diet usually search long food lists, and the lists often lack Filipino dishes or contain entries that nobody has verified. Language models can estimate nutrition from a sentence, but their numbers have no traceable source. This paper presents NutriSync-RAG, a web application that records strength workouts and GPS activities and estimates meals from free text or a photo. A retrieval-based matcher splits a meal into items, finds each food in a table of 101 Filipino dishes and 7,793 United States Department of Agriculture foods, selects the household portion that fits the stated amount, and scales the macronutrients of that row. No language model supplies a nutrient value. On three sets with 93 written meals in total, the matcher chose the right food, or a close variant of it, in 87.5% to 89.1% of items. The mean calorie error per set was 7.8% to 13.8%, and 72 of the 93 meals were within 10% of the reference. A hash embedding that needs no model gave a lower calorie error than word matching alone, a neural sentence embedding, and a static embedding on all three sets. The references come from the same food tables and no meal was weighed, so these results describe parsing, matching and portion choice rather than real-world accuracy. The system is deployed on a public web address with 99 automated tests.

Index Terms: diet logging, food composition table, information retrieval, Philippine cuisine, physical activity, retrieval-augmented generation, web application

## I. Introduction

Recording meals is one of the harder parts of following a nutrition plan. A user must find every ingredient in a database, choose among similar entries, and convert a cup or a piece into grams. The quality of the result depends on the database. A study of Canadian endurance athletes found poor validity for energy, carbohydrate and protein in one popular application and pointed to non-verified consumer entries as a possible reason, while a second application showed good validity for most nutrients [1]. An earlier validation against a national food table found strong correlations for energy and macronutrients but weak ones for nutrients such as cholesterol [2].

Two further problems motivate this work. First, Filipino dishes such as *sinigang* and *adobo* are poorly covered by general databases, although national tables exist for both the United States [3] and the Philippines [4]. Second, training changes daily energy needs, yet many trackers keep a fixed target.

Large language models offer an appealing shortcut: the user writes a sentence and receives numbers. Those numbers, however, carry no provenance. Retrieval-augmented generation addresses this in general by conditioning a model on retrieved documents [5], [6]. For nutrition, the argument can be taken one step further. The answer is a table lookup followed by arithmetic, so the generation step can be removed entirely.

The objective was to build and evaluate a web application that estimates a typed meal from published food tables and adjusts daily targets to recorded training. Specifically, the work aimed to (1) trace every nutrient value to a table row, (2) link strength and GPS activity to the targets of the day, (3) deploy the system with automated tests, and (4) measure how close the estimates are to the tables. The users are athletes, who log training and meals, and coaches, who manage the exercise library and review scans.

This paper makes four contributions:

- a meal matcher over Philippine and United States food tables in which every number traces to a table row;
- an evaluation on 93 meals in three sets, with a plain account of which sets influenced the design;
- a measured comparison of word matching, a hash embedding, a neural embedding and a static embedding for this task; and
- a deployed and tested application that links meal logging to strength and GPS activity.

## II. Related Work

### A. Commercial Food Trackers

MyFitnessPal and Cronometer are search-based trackers. Evenepoel *et al.* compared MyFitnessPal with the Belgian food table using four-day records from 50 participants and reported correlations of 0.96 for energy and 0.90 for carbohydrate, fat and protein after cleaning the data, but only 0.51 for cholesterol [2]. Morello *et al.* entered 43 three-day records from athletes and found that Cronometer had good to excellent inter-rater reliability for all nutrients and good validity for most, while MyFitnessPal did not [1]. Both studies indicate that the source of the food data matters as much as the interface.

### B. Language Models for Nutrition

NutriBench provides 11,857 meal descriptions and was used to test twelve language models on carbohydrate estimation, with and without retrieval; the models gave estimates comparable with those of nutritionists and were much faster [7]. A comparison of nine general-purpose models with the Chinese food composition table found excellent agreement for energy, fat and carbohydrate overall, but individual foods sometimes had substantial errors, and the authors recommend verification against validated food-composition resources for clinical and other high-stakes use [8]. The present work takes the same direction by taking every value from a food table.

### C. Images and Retrieval

Food-101 [9] and Nutrition5k [10] supported image-based recognition and nutrition estimation. Multimodal language models have since been examined for dietary assessment [11]. DietAI24 combines such a model with retrieval from an authoritative United States database and reports a 63% reduction in mean absolute error (MAE) for food weight and four nutrients on mixed dishes compared with existing methods [12]. It is the closest system to ours: both ground their numbers in a food database. DietAI24 starts from photographs and was tested on the ASA24 and Nutrition5k data, whereas our matcher starts from text, covers Filipino dishes, and needs no language model for text input.

Table I compares these systems.

| System | Input | Source of nutrient values | Reported evaluation |
| :--- | :--- | :--- | :--- |
| MyFitnessPal [1], [2] | Search | Database with non-verified user entries | Energy r = 0.96 vs. Belgian table [2]; poor validity for energy, carbohydrate and protein in athletes [1] |
| Cronometer [1] | Search | Application food database | Good validity for most nutrients in athletes [1] |
| DietAI24 [12] | Photo | FNDDS through retrieval | 63% lower MAE for food weight and four nutrients on mixed dishes |
| NutriSync-RAG | Text, optional photo | FNRI values and USDA SR Legacy rows | 10.2% mean calorie error on 93 written meals; no weighed meals |

*TABLE I. Comparison of Nutrition Tracking Systems*

### D. Text Similarity

Sentence embeddings place texts with similar meaning close together [13]. Static embeddings, such as those produced by Model2Vec, reduce a sentence model to a lookup table and run without a neural network [14]. Section V tests whether either helps to match short food names.

## III. System Design

### A. Architecture

Fig. 1 shows the system. The browser runs a React single-page application and communicates only with a REST API of 43 operations written in FastAPI. The API reads and writes a PostgreSQL 17 database with 14 tables. The browser holds no database credentials and no model keys. Resources are plural nouns under /api/v1, lists are paginated, errors share one JSON shape, and the OpenAPI description is served at /api/docs. A photo, when one is sent, is forwarded by the API to an external vision model; text scans use no external service.

![Fig. 1. System architecture. Solid lines are used by every request; the dashed line is used only when a photo is sent.](figures/fig1-architecture.png)

### B. Knowledge Base

The knowledge base has 7,894 foods. Of these, 7,793 were converted from the SR Legacy release of USDA FoodData Central [3], each with per-100 g energy, protein, carbohydrate and fat and up to eight household portions. The other 101 are Filipino dishes with values entered from the food composition data of the Department of Science and Technology, Food and Nutrition Research Institute (FNRI) [4].

### C. Meal Matching

Fig. 2 summarizes the matcher. A description such as "chicken adobo with 1 cup rice and a boiled egg" is split at connectors (*with*, *and*, *plus*, *on*, commas and the Filipino *saka*). The amount and unit of each item are read, including number words and Filipino words such as *isang* (one) and *tasa* (cup). Filipino food words such as *kanin* (rice) and *itlog* (egg) are mapped to their English equivalents.

![Fig. 2. Meal matching pipeline. The dashed branch is used only when a photo is sent.](figures/fig2-pipeline.png)

Foods that share at least one stemmed word with the item become candidates. Each candidate receives the score

$$ S = 0.8 P min(1, W + B) + 0.2 E $$ (1)

where *W* is the word-match score, *E* is the cosine similarity of the embeddings, *B* is a bonus of 0.10 when the first part of the food name is fully covered by the query, and *P* is the product of penalties of 0.85 for an unrequested form (for example powder, peel or juice) and for a dry or raw staple. The word-match score is

$$ W = 0.75 R + 0.25 C $$ (2)

where *R* is the recall of query words, with preparation words counted at half weight, and *C* is the precision over the core words of the food name.

A score of at least 0.60 is reported as high confidence and 0.40 to 0.59 as low. Below 0.40 the item is reported as not found and contributes no calories. The household portion that fits the unit is then selected, and the per-100 g values are scaled:

$$ kcal = \sum (g_i / 100) k_i $$ (3)

where *g* is the number of grams and *k* the energy per 100 g of item *i*. Protein, carbohydrate and fat are computed in the same way. Table II shows the full calculation for the example above, whose total is 505 kcal, 37.4 g protein, 48.5 g carbohydrate and 16.8 g fat.

| Item | Matched row | Score | Grams | kcal |
| :--- | :--- | :---: | :---: | :---: |
| chicken adobo | Adobong Manok (185 kcal per 100 g) | 0.88 | 120 | 222.0 |
| 1 cup rice | Cooked White Rice (130) | 1.00 | 158 | 205.4 |
| a boiled egg | Hard-boiled Egg (155) | 1.00 | 50 | 77.5 |

*TABLE II. Worked Example of One Scan*

Every scan is stored with its input, the retrieved food identifiers, the score, the predicted macronutrients, the matcher version, the latency and the embedding used. The response is marked as machine-generated, and the user can edit amounts or remove items before anything is saved.

### D. Photo Input

A photo is reduced to 1024 pixels in the browser. The server asks a vision model to name the foods and estimate grams, and falls back to a second provider if the first fails. The resulting text passes through the same matcher, so nutrient values still come only from the tables. Amounts typed by the user replace those estimated from the photo. This path has not been evaluated.

### E. Activity-Adjusted Targets

Energy expenditure is estimated from body weight, duration, distance and elevation gain. Strength training and hiking use a metabolic equivalent (MET) of 6.0, and cycling uses 6.8 to 12.0 according to speed, following the style of the Compendium of Physical Activities [15]. Running uses 1.036 kcal (15% more on trails) and walking 0.53 kcal per kilogram per kilometre. The estimated energy is added to the calorie target of the day; 60% of it is assigned to carbohydrate and 15% to fat, and 20 g of protein is added on strength days. Heart rate is not used.

GPS points with an accuracy worse than 35 m, steps shorter than 3 m, and jumps faster than 12 m/s are discarded before distances are summed with the haversine formula.

A day is counted from midnight to midnight in the time zone of the user, which the browser sends with the request.

### F. Data Model

Fig. 3 shows the relationships. The 14 tables form five groups: accounts and sign-in attempts; workouts, sets, exercises and reusable routines; GPS activities; foods, meal logs and scan records; and community posts, comments and kudos. A meal log keeps a reference to the scan that produced it, so any saved meal can be traced to its input and to the rows that were retrieved. All schema changes are versioned in six migrations.

![Fig. 3. The 14 tables and their foreign keys. A crow's foot marks the many side.](figures/fig3-erd.png)

### G. Security and Privacy

Passwords are hashed with bcrypt, and sessions use signed JSON Web Tokens [16]. The two roles, athlete and coach, are checked on the server in each endpoint. Sign-in is limited to five attempts per minute per e-mail address, counted in the database so that all server instances share the limit. In line with the Data Privacy Act of 2012 [17], an activity can be kept private, and other users never receive the first and last 200 m of a shared route.

## IV. Implementation and Deployment

The frontend uses React 18, TypeScript, Vite and Tailwind CSS. It is designed for phones first, with light and dark themes (Fig. 4). The backend uses Python with asynchronous SQLAlchemy and Alembic migrations.

![Fig. 4. Application screens on a phone: (a) meal scan result, (b) dashboard with the activity-adjusted target, (c) GPS recording in the dark theme.](figures/fig4-screens.png)

The matcher loads all foods into memory once per server instance and builds an index from words to foods. Only foods that share a word with the query are scored, and embedding similarities are computed in one matrix operation. A food with no shared word can reach a score of at most 0.2, which is below every threshold, so the shortcut does not change the result; this was confirmed on 60 meals. It reduced matching time from about 1.2 s to between 50 and 80 ms per meal on the development machine.

The deployed embedding is a deterministic 384-dimension hash projection of the words and character pairs in the text. It needs no model file, which keeps the server small.

The application is hosted on Vercel, with the frontend as static files and the API as a Python function, and the database on Supabase. The same system also starts with one Docker Compose command behind a Caddy proxy. Continuous integration runs linters, 51 backend tests (79% line coverage), 32 frontend component tests and 16 browser tests on each pull request. The browser tests run against a complete container stack and include a check that seven pages fit a 360-pixel screen. Each merge to the main branch is deployed automatically, and a workflow then waits until the public health endpoint reports the new commit.

## V. Evaluation

### A. Method

Each test meal consists of a description, the expected foods as exact table rows, and the expected grams. The reference energy is computed from those rows. *Family* scores count a hit when the correct food is found in any variant, such as raw or cooked broccoli; *exact* scores require the specific row. Calorie error is the mean absolute percentage error (MAPE) of the meal total.

Three sets were used. The *tuned* set (28 meals) was available while the matcher was developed. The *held-out* set (32 meals) was written from the tables before the matcher was run on it, and its failures were then inspected. The *third* set (33 meals) was written before the latest changes, and its largest errors were also inspected. All three sets therefore influenced the design.

### B. Matching and Calorie Error

Table III shows the results. Precision and recall were equal in every set.

| Set | Meals | Family | Exact | MAPE | Protein MAE | Within 10% |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| Tuned | 28 | 89.1% | 76.4% | 7.8% | 3.1 g | 21 |
| Held-out | 32 | 87.5% | 65.6% | 13.8% | 1.3 g | 25 |
| Third | 33 | 88.7% | 74.2% | 8.6% | 2.8 g | 26 |
| All | 93 | - | - | 10.2% | - | 72 |

*TABLE III. Scanner Results on Three Meal Sets*

The distribution is uneven. The median error over all 93 meals is 0.0%, since most meals resolve to the expected rows and portions, and 79 of 93 meals are within 20%. The mean is raised by a small number of large errors: "boiled shrimp with 1 ear of corn" was overestimated by 151.9%, "roasted chicken thigh with 1 cup carrots" by 108.4%, and "a frankfurter on 1 slice whole wheat bread" by 76.4%. In practice a user sees either a good estimate or a visibly wrong item, which is why the interface lists each item and asks for confirmation.

In its first run on the held-out set, the matcher had a family recall of 76.6% and a MAPE of 33.4%. Correcting the grading of preparation words and repairing the faults found by inspection led to the values in Table III.

The 14 meals with an error above 20% were examined individually. In 3 of them, the matched foods were exactly those expected and the difference came only from the assumed portion, as in "pizza and coke", where no amount was given. In the other 11, at least one item was matched to a different variant or a related food. Typical cases are dry instead of cooked oatmeal, chicken skin instead of chicken thigh, nonfat instead of whole-milk mozzarella, and pita instead of sliced bread. These are the cases in which a short description leaves the variant open, and a small difference in wording selects a row with a very different energy density. Only exact-row scores reveal them, which explains the gap between the family and exact columns of Table III.

### C. Choice of Embedding

Table IV and Fig. 5 compare four choices at the deployed weight of 0.2. For word matching the weight is zero.

| Variant | Family, tuned / held-out / third | MAPE, tuned / held-out / third |
| :--- | :---: | :---: |
| Words only | 85.5 / 89.1 / 88.7% | 10.8 / 14.9 / 8.8% |
| Hash (deployed) | 89.1 / 87.5 / 88.7% | 7.8 / 13.8 / 8.6% |
| MiniLM, neural [13] | 87.3 / 87.5 / 91.9% | 16.8 / 16.6 / 10.2% |
| Model2Vec, static [14] | 87.3 / 89.1 / 93.5% | 17.3 / 14.5 / 10.7% |

*TABLE IV. Effect of the Embedding. Family Values Are Recall, Except for Model2Vec, Where Precision Was Recorded*

![Fig. 5. Calorie error (MAPE) by embedding choice on the three sets. Lower is better.](figures/fig5-mape.png)

Both learned embeddings found more foods on the third set, and the static one also on the held-out set. Their calorie error was nevertheless higher than that of the hash embedding on all three sets. A likely explanation is that a semantically close variant, such as a fried instead of a boiled food, can have a very different energy density, and that the bonuses and thresholds were tuned with the hash embedding. The neural model was also slower, at 95 to 105 ms per meal. Raising the weight of the static embedding to 0.3 and 0.4 did not bring its error below that of the hash embedding. Because the sets are small, with one item equal to roughly 1.5 to 2 percentage points, differences of a few points should not be over-interpreted.

### D. Sensitivity to the Embedding Weight

Table V varies the weight of the hash embedding. Weights from 0.1 to 0.3 give similar results, and the error rises sharply at 0.4 and above, where the embedding begins to override clear word matches. The deployed weight of 0.2 lies inside the stable range and gives the lowest, or equally lowest, calorie error on every set.

| Weight | Family recall, tuned / held-out / third | MAPE, tuned / held-out / third |
| :---: | :---: | :---: |
| 0 | 85.5 / 89.1 / 88.7% | 10.8 / 14.9 / 8.8% |
| 0.1 | 87.3 / 89.1 / 88.7% | 9.3 / 14.0 / 8.6% |
| 0.2 | 89.1 / 87.5 / 88.7% | 7.8 / 13.8 / 8.6% |
| 0.3 | 89.1 / 87.5 / 88.7% | 7.8 / 14.5 / 8.6% |
| 0.4 | 87.3 / 87.5 / 87.1% | 16.8 / 16.5 / 10.1% |
| 0.5 | 87.3 / 87.5 / 87.1% | 17.0 / 20.7 / 10.1% |

*TABLE V. Sensitivity to the Weight of the Hash Embedding*

### E. Response Time

Five scans were logged on the deployed system on November 24, 2026. Two on a cold server instance took 2.0 s and 3.1 s, because the instance first loads the foods and builds the index. Three on a warm instance took 30, 241 and 249 ms. This sample is too small for a performance claim, and no load test was run.

### F. Usability

No usability study was conducted. The System Usability Scale [18], for which a mean of 68 is a suitable benchmark for digital health applications other than physical activity applications, which average 83 [19], and the product quality model of ISO/IEC 25010 [20] are planned for a later study with consenting participants. No usability score is claimed here.

## VI. Discussion and Limitations

The main finding is that a simple and inspectable matcher is sufficient for most short meal descriptions, and that a stronger language representation did not reduce calorie error in this setting. Finding the right food and finding the right number are different goals: a model that is better at the first can be worse at the second.

The sensitivity analysis supports this reading. A small contribution from the embedding helps to separate rows whose words overlap equally, while a large contribution lets vague similarity override an exact word. For short food names written by one person, the words themselves carry most of the information.

The design also has a practical benefit. Every estimate can be explained by pointing to a row, an amount and a multiplication, and the stored record allows a coach to examine any past scan.

The following limitations apply.

- *Reference values.* They come from the tables that the matcher reads, and no meal was weighed. The results measure consistency in parsing, matching and portion choice. A procedure for weighed meals is provided with the source code.
- *Test sets.* All sets were written by the author, influenced the design and are small. The weight of the embedding was chosen with the same sets that are reported. A new set, frozen before testing, is needed for a clean estimate.
- *Filipino data.* The source page of each of the 101 values is not recorded, and the values have not been independently checked against the published tables.
- *Coverage.* Dishes that are in neither table are reported as not found. When no amount is given, one serving is assumed.
- *Photo input.* It is implemented but has not been evaluated.
- *Row-level security.* Policies are defined in the database, but the application role bypasses them, so data separation depends on checks in each endpoint. One endpoint was found to lack such a check during a review; it was corrected and a test was added.
- *Users.* No study with users has been carried out.

## VII. Conclusion and Future Work

NutriSync-RAG estimates meals by retrieving rows from published food tables and links the result to recorded training. On 93 written meals it found the right food, or a close variant of it, in 87.5% to 89.1% of items, depending on the set, with a mean calorie error of 10.2% and 72 meals within 10% of the reference. A hash embedding that requires no model performed better on calorie error than word matching alone and two learned embeddings. The system is publicly deployed and covered by 99 automated tests.

Future work will weigh real meals, document the source of each Filipino value and extend the list, evaluate photo input, make row-level security effective with a separate database role, and carry out a usability study.

## Acknowledgment

The author thanks Rinante M. Buntod, adviser and instructor of ITSD 85. Nutrient data come from USDA FoodData Central, which is in the public domain, and from DOST-FNRI values. Maps use OpenStreetMap data through the Leaflet library. *Declaration of AI use:* AI coding assistants (Claude by Anthropic and Gemini models through Google Antigravity) were used under the author's direction to write and refactor code and tests, run the evaluations, audit documentation, search for literature, prepare the figures and draft the text of every section of this paper. The output was checked with the automated tests, by re-running the evaluations, and by comparing statements with the source code and with the records of the cited works. The tools are not authors. The author confirms this declaration and takes full responsibility for the content.

## References

[1] O. Morello, L. McPhee, M. Kucab, N. Bellissimo, and J. O. Totosy de Zepetnek, "Reliability and validity of nutrient assessment applications for Canadian endurance athletes: MyFitnessPal and Cronometer," *J. Hum. Nutr. Diet.*, vol. 38, no. 5, Oct. 2025, Art. no. e70148, doi: 10.1111/jhn.70148.
[2] C. Evenepoel, E. Clevers, L. Deroover, W. Van Loo, C. Matthys, and K. Verbeke, "Accuracy of nutrient calculations using the consumer-focused online app MyFitnessPal: Validation study," *J. Med. Internet Res.*, vol. 22, no. 10, Oct. 2020, Art. no. e18237, doi: 10.2196/18237.
[3] N. K. Fukagawa, K. McKillop, P. R. Pehrsson, A. Moshfegh, J. Harnly, and J. Finley, "USDA's FoodData Central: What is it and why is it needed today?," *Am. J. Clin. Nutr.*, vol. 115, no. 3, pp. 619–624, Mar. 2022, doi: 10.1093/ajcn/nqab397.
[4] Department of Science and Technology, Food and Nutrition Research Institute, "Philippine Food Composition Tables Online Database (PhilFCT)," Release 1, Dec. 2019. Accessed: Nov. 29, 2026. [Online]. Available: https://i.fnri.dost.gov.ph/fct/library
[5] P. Lewis *et al.*, "Retrieval-augmented generation for knowledge-intensive NLP tasks," in *Advances in Neural Information Processing Systems*, vol. 33, 2020, pp. 9459–9474.
[6] Y. Gao *et al.*, "Retrieval-augmented generation for large language models: A survey," 2023, *arXiv:2312.10997*.
[7] A. Hua, M. P. Dhaliwal, L. Pullela, R. Burke, and Y. Qin, "NutriBench: A dataset for evaluating large language models on nutrition estimation from meal descriptions," in *Proc. Int. Conf. Learn. Represent. (ICLR)*, 2025, *arXiv:2407.12843*.
[8] Y. Cao, Z. Liu, N. Wang, M. Chen, and H. Wang, "Text-based nutrient estimation by large language models: A comparative evaluation against the Chinese Food Composition Table," *Front. Nutr.*, vol. 13, Oct. 2026, Art. no. 1952757, doi: 10.3389/fnut.2026.1952757.
[9] L. Bossard, M. Guillaumin, and L. Van Gool, "Food-101 – Mining discriminative components with random forests," in *Computer Vision – ECCV 2014*, 2014, pp. 446–461, doi: 10.1007/978-3-319-10599-4_29.
[10] Q. Thames *et al.*, "Nutrition5k: Towards automatic nutritional understanding of generic food," in *Proc. IEEE/CVF Conf. Comput. Vis. Pattern Recognit. (CVPR)*, 2021, pp. 8899–8907, doi: 10.1109/CVPR46437.2021.00879.
[11] F. P.-W. Lo *et al.*, "Dietary assessment with multimodal ChatGPT: A systematic analysis," *IEEE J. Biomed. Health Inform.*, vol. 28, no. 12, pp. 7577–7587, Dec. 2024, doi: 10.1109/JBHI.2024.3417280.
[12] R. Yan *et al.*, "DietAI24 as a framework for comprehensive nutrition estimation using multimodal large language models," *Commun. Med.*, vol. 5, no. 1, Nov. 2025, Art. no. 458, doi: 10.1038/s43856-025-01159-0.
[13] N. Reimers and I. Gurevych, "Sentence-BERT: Sentence embeddings using Siamese BERT-networks," in *Proc. Conf. Empirical Methods Natural Lang. Process. and Int. Joint Conf. Natural Lang. Process. (EMNLP-IJCNLP)*, Hong Kong, China, Nov. 2019, pp. 3982–3992, doi: 10.18653/v1/D19-1410.
[14] S. Tulkens and T. van Dongen, "Model2Vec: Fast state-of-the-art static embeddings," Zenodo, 2024, doi: 10.5281/zenodo.17270888.
[15] S. D. Herrmann *et al.*, "2024 Adult Compendium of Physical Activities: A third update of the energy costs of human activities," *J. Sport Health Sci.*, vol. 13, no. 1, pp. 6–12, Jan. 2024, doi: 10.1016/j.jshs.2023.10.010.
[16] M. Jones, J. Bradley, and N. Sakimura, "JSON Web Token (JWT)," Internet Eng. Task Force, RFC 7519, May 2015, doi: 10.17487/RFC7519.
[17] *Data Privacy Act of 2012*, Republic Act No. 10173, Republic of the Philippines, 2012.
[18] J. Brooke, "SUS: A 'quick and dirty' usability scale," in *Usability Evaluation in Industry*, P. W. Jordan, B. Thomas, B. A. Weerdmeester, and I. L. McClelland, Eds. London, U.K.: Taylor & Francis, 1996, pp. 189–194.
[19] M. Hyzy *et al.*, "System Usability Scale benchmarking for digital health apps: Meta-analysis," *JMIR mHealth uHealth*, vol. 10, no. 8, Aug. 2022, Art. no. e37290, doi: 10.2196/37290.
[20] *Systems and Software Engineering – Systems and Software Quality Requirements and Evaluation (SQuaRE) – Product Quality Model*, ISO/IEC 25010:2023, 2023.
