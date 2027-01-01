## Glossary

### Data & Corpus
* **Amazon X-Ray scene data:** Timestamped scene blocks and visible character appearances (including non-speaking roles) from US Amazon Prime Video films, sourced from Shrestha et al. (2026). X-Ray "scenes" are platform-defined blocks whose duration varies across films (roughly 1 to 6+ minutes per block).
* **Cleaned fiction corpus (`n = 3,047`):** Final movie sample after excluding interview-style documentaries, films with unresolved `Unknown`-gender protagonists or core characters, and 47 stand-up comedy and live concert films.
* **Director gender:** Classified as `Male`, `Female`, `Mixed Co-Dir.`, `Non-binary`, or `Unknown` using IMDb (`title.crew`, `name.basics`) linked to Wikidata (`wdt:P345` → `wdt:P21`).
* **Release era:** Hybrid time buckets balancing film history and usable sample sizes: `Pre-1990`, `1990s`, `2000s`, `2010s`, and `2020s (2020–2023)`.
* **Genre (multi-genre exploded):** 20 IMDb genre tags (minimum `n ≥ 30` films each). Multi-genre films are counted in every tag they carry.

### Character Filtering & Roles
* **Major character:** A recurring character meeting both noise-reduction filters (`num_scenes >= 2` **and** `screen_time_share >= 5%` of film runtime), designed to exclude one-scene extras/bit parts and brief background nods.
* **Core character (top 4 non-protagonist):** The 4 highest-ranked Major characters **excluding** the protagonist(s). Using a fixed top-4 supporting circle keeps `sole` and `ensemble` films comparable and avoids mechanically counting the lead's own gender.
* **Protagonist type:**
  * `sole male` / `sole female`: Films led by a single primary protagonist.
  * `ensemble male` / `ensemble female` / `ensemble co-ed`: Films with multiple co-leads, grouped by whether those leads are all men, all women, or mixed gender.
* **Screen-time rank (`#1`, `#2`, …):** Descending order of X-Ray scene-block duration within a film. Exact ties occur when characters appear in identical scene blocks (`Mixed` denotes a tie between a man and a woman for that rank). *Note:* Rank `#1` does not always equal the protagonist (e.g., recurring villains can occasionally out-appear the heroes).

### Screen Time & Relational Metrics
* **`protag_share`:** Total duration of X-Ray scene blocks containing the protagonist divided by film runtime. Measures *scene-block co-presence*, not exact frame-level seconds on camera.
* **`solo_share`:** Share of film runtime in scene blocks where the protagonist is the *only* qualifying character present.
* **`dominance`:** A character's screen time divided by the `#2`-ranked character's screen time (`screen_time / rank2_screen_time`). Greater than `1.0×` for `#1`, equal to `1.000×` for `#2`, and below `1.0×` for `#3+`.
* **`same_gender` / `opp_gender` share (`men_only` / `women_only`):** Share of runtime spent in scene blocks where *all other* qualifying characters besides the focal protagonist are the same gender or the opposite gender. Because the focal lead is excluded from "others," a 2-man + 1-woman scene counts as `mixed` for either man and `men_only` for the woman.
* **`mixed_gender` share:** Scene blocks containing at least one qualifying man *and* at least one qualifying woman besides the focal protagonist.
* **`top_same_rank` / `top_opp_rank`:** Overall screen-time rank of the highest-ranked *other* character of the same or opposite gender. (`<= #2` counts ties at `#2`.)
* **Shared screen time w/ `#1` man / `#1` woman:** Share of the focal protagonist's screen time in which they co-appear with the film's highest-ranked man or woman (regardless of who else is in the scene). The **`(not #1)`** qualifier excludes protagonists who *are* themselves the `#1`-ranked character of that gender, preventing self-pairing.

### Dialogue Density (`.ttml2` Subtitles)
* **`overall_wpm`:** Total subtitle words divided by film runtime (words per minute). Measures *scene-level* dialogue density, not per-speaker dialogue (`.ttml2` subtitles do not consistently identify speakers).
* **Relative WPM (`protag_rel`, `solo_rel`, `same_rel`, `opp_rel`, `mixed_rel`):** Words per minute inside a given scene category divided by that film's `overall_wpm`. `1.00×` equals the film's average pace; `>1.00×` is denser/faster; `<1.00×` is quieter/sparser. Blank/`NaN` entries indicate no qualifying scenes in that bucket.
