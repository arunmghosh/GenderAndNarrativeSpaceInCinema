## Blog Post
[For background on my investigation, see my Medium blog post](https://medium.com/@electric.rockfan/do-male-and-female-protagonists-occupy-the-same-narrative-space-dd77516c0eb5?sharedUserId=electric.rockfan)

## Glossary

### Data & Corpus
* **Amazon X-Ray scene data:** Timestamped scene blocks and visible character appearances (including non-speaking roles) from US Amazon Prime Video films, sourced from Shrestha et al. (2026). X-Ray "scenes" are platform-defined blocks whose duration varies across films (roughly 1 to 6+ minutes per block).
* **Cleaned fiction corpus (`n = 3,047`):** Final movie sample after excluding pure documentaries, interview-style documentaries, films with unresolved `Unknown`-gender protagonists or core characters, empty/broken sole-protagonist X-Ray entries, and 47 stand-up comedy, live concert, and variety specials.
* **Director gender:** Classified in CSVs as `Male`, `Female`, `Mixed` (plotted as `Mixed Co-Dir.`), `Non-binary`, or `Unknown` using IMDb (`title.crew`, `name.basics`) linked to Wikidata (`wdt:P345` → `wdt:P21`).
* **Release era:** Hybrid time buckets balancing film history and usable sample sizes: `pre-1990`, `1990s`, `2000s`, `2010s`, and `2020s` (covering 2020–2023).
* **Genre (multi-genre exploded):** 20 IMDb genre tags (minimum `n ≥ 30` films each; no `Other` bucket remaining). Multi-genre films are counted in every tag they carry.

### Character Filtering & Roles
* **Major character:** A recurring character meeting both noise-reduction filters (`num_scenes >= 2` **and** `screen_time_share >= 5%` of film runtime), designed to exclude one-scene extras/bit parts and brief background nods.
* **Core character (top 4 non-protagonist):** The 4 highest-ranked Major characters **excluding** the protagonist(s). Using a fixed top-4 supporting circle keeps `sole` and `ensemble` films comparable and avoids mechanically counting the lead's own gender.
* **Protagonist type:**
  * `sole male` / `sole female`: Films led by a single primary protagonist.
  * `ensemble male` / `ensemble female` / `ensemble co-ed`: Films with multiple co-leads, grouped by whether those leads are all men, all women, or mixed gender.
* **Screen-time rank (`#1`, `#2`, …):** Descending order of X-Ray scene-block duration within a film. Exact ties occur when characters appear in identical scene blocks (`Mixed` denotes a tie between a man and a woman for that rank). *Note:* Rank `#1` does not always equal the protagonist (e.g., recurring villains can occasionally out-appear the heroes).

### Screen Time & Relational Metrics
* **`protagonist_screen_time_share`:** Total duration of X-Ray scene blocks containing the protagonist divided by film runtime. Measures *scene-block co-presence*, not exact frame-level seconds on camera.
* **`solo_screen_time_share`:** Share of film runtime in scene blocks where the protagonist is the *only* qualifying Major character present.
* **`screen_time_dominance`:**
  * In **sole-protagonist tables** (`indv_screen_time_share.csv`), the protagonist's screen time divided by the *top other* character's screen time (`>= 1.0×` for `#1`, equal to `1.000×` on exact ties at `#1`, and `< 1.0×` for `#2+`).
  * In **ensemble tables** (`ensemble_screen_time_share.csv`), the protagonist's screen time divided by the film's `#2`-ranked character's screen time (`>= 1.0×` for `#1`, equal to `1.000×` on exact ties at `#1` or for `#2`, and `< 1.0×` for `#3+`).
* **`same_gender` / `opp_gender` share (`men_only` / `women_only`):** Share of film runtime spent in scene blocks where *all other* qualifying characters besides the focal protagonist are the same gender or the opposite gender. Because the focal lead is excluded from "others," a 2-man + 1-woman scene counts as `mixed` for either man and `men_only` for the woman. Stored as `same_gender_screen_time_share` / `opp_gender_screen_time_share` in the sole tables and `men_only_screen_time_share` / `women_only_screen_time_share` in `ensemble_relational_screen_time_share.csv` and `filters.csv`.
* **`mixed_gender` share:** Scene blocks containing at least one qualifying man *and* at least one qualifying woman besides the focal protagonist (not stored as its own screen-time column, though dialogue density for this bucket is stored as `mixed_gender_rel_wpm`).
* **`top_same_rank` / `top_opp_rank`:** Overall screen-time rank of the highest-ranked *other* character of the same or opposite gender. (`<= #2` counts ties at `#2`.)
* **Shared screen time w/ `#1` man / `#1` woman:** Share of **film runtime** in which the focal protagonist co-appears with the film's highest-ranked man or woman (regardless of who else is in the scene). Stored as `shared_with_top_man_share` / `shared_with_top_woman_share` in `ensemble_relational_screen_time_share.csv` and `filters.csv` (with `N/A` / **`(not #1)`** when the protagonist *is* themselves the `#1`-ranked character of that gender, preventing self-pairing, or when no qualifying character of that gender exists), and as `top_same_shared_screen_time_share` / `top_opp_shared_screen_time_share` in the sole tables (always pairing with the highest-ranked *other* character).

### Dialogue Density (`.ttml2` Subtitles)
* **`overall_wpm`:** Total subtitle words divided by film runtime (words per minute). Measures *scene-level* dialogue density, not per-speaker dialogue (`.ttml2` subtitles do not consistently identify speakers).
* **Relative WPM (`protagonist_rel_wpm`, `solo_rel_wpm`, `same_gender_rel_wpm`, `opp_gender_rel_wpm`, `mixed_gender_rel_wpm`):** Words per minute inside a given scene category divided by that film's `overall_wpm`. `1.00×` equals the film's average pace; `>1.00×` is denser/faster; `<1.00×` is quieter/sparser. Stored as `N/A` when a film lacks English subtitles or has no qualifying scenes in that bucket.


---

## Figures

All figures are generated from the cleaned **3,047-film** scripted narrative corpus derived from the Shrestha et al. (2026) Amazon X-Ray US + IMDb dataset (pure documentaries, stand-up specials, and live concerts excluded). Major/core characters are those appearing in at least 2 scenes with at least 5% screen-time share.

### 1. Corpus Overview (`01_dataset_overview.png`)
![Full Amazon X-Ray Scripted Narrative Film Corpus](full_amazon_xray/figures/01_dataset_overview.png)

Summarizes the composition of the 3,047-film dataset across two panels:
- **Left — Distribution by Protagonist Type:** Horizontal bar chart breaking films into *Sole Male* (1,095; 35.9%), *Ensemble Co-ed* (860; 28.2%), *Sole Female* (612; 20.1%), *Ensemble Male* (349; 11.5%), and *Ensemble Female* (131; 4.3%).
- **Right — Release Year Distribution by Decade:** Film counts from 1931 to 2023 (median year: 2018), heavily skewed toward recent releases—1,286 in the 2010s and 1,085 in 2020–23, versus 5–316 per decade prior to 2010.

### 2. Supporting Cast Gender Representation (`02_supporting_cast_gender_representation.png`)
![Supporting Cast Gender Share](full_amazon_xray/figures/02_supporting_cast_gender_representation.png)

Stacked bar charts showing the mean per-film male/female share among **non-protagonist** supporting characters (protagonists excluded) across all five protagonist types, compared against a 50% parity line:
- **Left — All Non-Protagonist Major Characters:** Supporting casts remain ~60–67% male regardless of who leads the film (*Sole Male*: 66.9% M / 33.1% F; *Sole Female*: 60.3% M / 39.7% F; *Ensemble Male*: 67.3% M / 32.7% F; *Ensemble Female*: 62.8% M / 37.2% F; *Ensemble Co-ed*: 63.9% M / 36.1% F).
- **Right — Top-4 Non-Protagonist Core Characters:** Nearly identical skew (61.8%–65.3% male across all categories). Note: in *Ensemble Co-ed* films (`n=860`), the co-equal protagonists themselves average 54.7% male / 45.3% female.

### 3. Sole-Protagonist Narrative Space (`03_sole_protagonist_narrative_space.png`)
![Sole-Protagonist Mirror-Image Gender Gaps](full_amazon_xray/figures/03_sole_protagonist_narrative_space.png)

Compares sole male (`n=1,095`) and sole female (`n=612`) protagonists across 1,707 solo-led films:
- **Left — Mean Screen-Time Shares (with 95% CI):** Both groups spend virtually the same total share on screen (88.4% vs. 88.6%) and the same tiny share completely solo (3.6% vs. 3.8%), but diverge sharply in single-gender co-present scenes. Sole male leads spend **18.2%** of runtime with only men and **9.9%** with only women; sole female leads flip to **8.2%** with only women and **25.0%** with only men.
- **Right — How Often Co-Star Ranks in Top 2:** Among sole male films, the top same-gender character ranks ≤#2 in **55.8%** of films (avg rank #2.58) vs. **48.5%** for the top opposite-gender character (#3.15). In sole female films, the top woman ranks ≤#2 only **30.7%** of the time (#3.52), while the top man ranks ≤#2 in **72.2%** of films (#2.39).

### 4. Ensemble Screen Time & Co-ed Top Billing (`04_ensemble_screen_time_and_ranks.png`)
![Ensemble Films Single-Gender Scene Share & Top Billing](full_amazon_xray/figures/04_ensemble_screen_time_and_ranks.png)

Examines relational screen time and screen-time ranking inside ensemble films:
- **Left — Time With Only Men vs. Only Women (with 95% CI):** One row per protagonist. In *Ensemble Male* (`n=976`) and *Ensemble Female* (`n=345`) films, protagonists spend **29.8%** vs. **0.9%** and **2.9%** vs. **18.6%** in men-only vs. women-only scenes, respectively. Inside *Ensemble Co-ed* films, male protagonists (`n=1,562`) spend **3.8%** with only men and **8.1%** with only women, whereas female protagonists (`n=1,230`) spend **19.0%** with only men and just **1.5%** with only women.
- **Right — Top Screen-Time Slots in Co-ed Ensembles:** Stacked shares of the #1 (`n=860`) and #2 (`n=858`) ranked characters by gender: men hold **48.8%** of #1 slots (vs. **30.9%** female, **20.2%** exact mixed tie) and **40.6%** of #2 slots (vs. **36.8%** female, **22.6%** mixed tie).

### 5. Relative Dialogue Density by Scene Type (`05_dialogue_density_by_scene_type.png`)
![Relative Dialogue Density by Scene Gender Composition](full_amazon_xray/figures/05_dialogue_density_by_scene_type.png)

Plots the mean relative scene dialogue rate (`category WPM ÷ overall film WPM`, with 95% CIs) across **5,820 protagonist rows**, excluding 152 films lacking English subtitle cues and 1 collapsed credit row (*Madea/Joe*):
- **Solo Scenes:** Much quieter across every group (~0.65×–0.72× baseline).
- **Same-Gender-Only Scenes:** Men-only scenes consistently sit above baseline (+4.5% to +5.2%), while women-only scenes cluster near 1.00×–1.02×.
- **Opposite-Gender-Only Scenes:** Male leads in women-only scenes drop below baseline (−1.5% to −5.7%), whereas female leads in men-only scenes sit right around baseline (~0.99×–1.02×).
- **Mixed-Gender Scenes:** Highest dialogue density across all groups (~1.06×–1.09× baseline).

### 6. Sole-Protagonist Dominance & Solo Share Distribution (`06_sole_dominance_and_solo_distribution.png`)
![Sole-Protagonist Dominance & Solo Share Distributions](full_amazon_xray/figures/06_sole_dominance_and_solo_distribution.png)

Distribution diagnostics for the 1,707 sole-protagonist films:
- **Left — Screen-Time Dominance Ratio (clipped at 3.6×):** Distribution of `protagonist screen time ÷ #2 character screen time`. Both distributions closely track each other, with median dominance of **1.30×** for sole male leads and **1.27×** for sole female leads.
- **Right — Solo Screen-Time Share Bins:** Explains why median solo share is ≈0%—**52.1%** of sole male films and **46.1%** of sole female films have **0%** solo scenes (with no other major characters present), and another 26.1% / 29.1% have >0%–5%. Only ~3.1–3.2% exceed 20% solo runtime.

### 7. Corpus Distributions: Genre, Era, and Director Gender (`07_genre_era_director_distributions.png`)
![Corpus Distributions: Genre, Era, and Director Gender](full_amazon_xray/figures/07_genre_era_director_distributions.png)

Three-panel overview of the metadata covariates used in downstream analyses (`n=3,047` films, sourced from IMDb and Wikidata SPARQL):
- **Left — Genre Distribution (20 Genres):** Multi-genre tags counted individually (minimum bucket ≥30 films; no `Other` category remaining). *Drama* leads (1,733; 56.9%), followed by *Comedy* (868; 28.5%), *Action* (705; 23.1%), and *Thriller* (676; 22.2%), down to *Western* (44; 1.4%) and *Musical* (32; 1.1%).
- **Middle — Era Distribution:** *Pre-1990* (216; 7.1%), *1990s* (144; 4.7%), *2000s* (316; 10.4%), *2010s* (1,286; 42.2%), and *2020s (2020–23)* (1,085; 35.6%).
- **Right — Director Gender Distribution:** *Male* (2,229; 73.2%), *Female* (246; 8.1%), *Mixed Co-Dir.* (31; 1.0%), *Non-binary* (1; 0.0%), and *Unknown* (540; 17.7%). Among known solo male/female directors (`n=2,475`), **90.1%** are male and **9.9%** are female.

### 8. Effect of Director Gender on Relational Screen Time (`08_director_gender_effect.png`)
![Effect of Director Gender on Relational Screen Time](full_amazon_xray/figures/08_director_gender_effect.png)

Analyzes all 5,820 protagonist rows by director gender (excluding 540 `Unknown`-director films and the single `Non-binary` director, *Afternoon Delight*), with 95% CIs:
- **Left — Single-Gender Scene Share:** Under **female directors**, female protagonists' women-only screen time nearly **triples** (**13.6%** vs. **4.8%** under male directors), while male protagonists also spend over twice as much time in women-only scenes (**12.0%** vs. **5.8%**) and half as much in men-only scenes (**8.0%** vs. **15.9%**).
- **Right — Shared Time w/ Top-Ranked Man & Woman (when not #1):** Mean share of **film runtime** co-present with the `#1` man or `#1` woman. Among female protagonists who are not the `#1` woman, co-present time with the `#1` woman rises from **62.6%** (male directors) to **71.2%** (female directors), while sharing with the `#1` man drops from **63.3%** to **55.3%**. Mixed co-director bars reflect small samples (`n=35` male, `n=30` female protagonists) and wide CIs.

### 9. Effect of Genre on Relational Screen Time (`09_genre_effect.png`)
![Effect of Genre on Relational Screen Time](full_amazon_xray/figures/09_genre_effect.png)

Compares relational screen time across all 20 genres (multi-genre films counted in each matching tag), sorted vertically by female protagonists' women-only share:
- **Left — Same-Gender-Only Narrative Space:** Female women-only share ranges from **0.2%** (*Western*), **0.5%** (*Animation*), and **1.1%** (*Musical*) up to **10.1%** (*Music*) and **11.9%** (*War*). Male men-only share peaks sharply in *War* (**44.3%**), *Western* (**29.1%**), *History* (**28.4%**), and *Biography* (**27.9%**).
- **Right — Opposite-Gender Co-Star Sharing:** Female protagonists generally share a larger share of **film runtime** with the `#1` man than male protagonists do with the `#1` woman—most notably in *Animation* (75.3% vs. 64.4%), *Sport* (72.3% vs. 58.1%), and *Western* (71.6% vs. 50.5%).

### 10. Effect of Release Era on Relational Screen Time (`10_era_effect.png`)
![Effect of Release Era on Relational Screen Time](full_amazon_xray/figures/10_era_effect.png)

Tracks longitudinal trends from `pre-1990` through `2020s (2020–23)` with 95% CIs:
- **Left — Single-Gender Scene Shares Over Time:** Male protagonists' men-only share fell from ~22.9% (pre-1990/1990s) to ~14.0% (2020s), while their women-only share rose from ~5.4% to ~8.9%. Female protagonists' women-only share nearly doubled from ~3.2–3.9% (pre-1990/1990s) to ~6.6% (2010s–2020s), though their men-only share stayed high (~16.7–23.4% across all eras; ~18.6% in the 2020s).
- **Right — Shared Time w/ Top-Ranked Man & Woman Over Time:** Plots mean shared share of **film runtime** with the `#1` man and `#1` woman (dashed lines exclude protagonists who are themselves the `#1`-ranked character of that gender). Male protagonists' shared time with the `#1` woman climbed from ~49% (pre-1990) to ~60% (2010s) before settling near ~56% (2020s), converging closely with female protagonists' shared time with the `#1` man (~58% in the 2020s).
