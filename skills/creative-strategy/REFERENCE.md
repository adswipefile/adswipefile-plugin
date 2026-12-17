# Creative strategy reference

The one place the creative-strategy skills define their words, evidence rules and job-to-tool mapping. When this file and a tool's own description disagree, the tool is right.

## Two kinds of evidence

| | Ad Swipe File | The user's own material |
| --- | --- | --- |
| Whose ads | Other brands' public ads | The user's brand (`get_my_brand` + user input) |
| What it knows | Copy, tags, breakdowns, run dates | Product facts, reviews, results |
| Spend, ROAS, sales | None | The user's own numbers |

- **Winning is the signal.** An ad its brand shows most (`place_in_brand`, `most_shown`) is a winning ad: say so plainly. A long run (`run.days_running`, `sort: "longest_running"`) backs it up. The library holds no spend, ROAS or sales figures, so never invent one; write "kept running for 94 days".
- **Link every ad.** Each ad cited carries its `url`.
- **The user's results are the user's.** Quote only numbers the user gave (pasted, uploaded, or another connector), and say where each came from.
- **A quote is a quote.** A customer quote is an exact substring of a review or post the user gave, never a paraphrase.
- **Competitor customers stay competitor customers.** Label another brand's reviews with the competitor's name; never present them as the user's testimonials or proof.
- **An intended persona is not the audience reached.** An ad made for a persona says who it was built for, not who saw it.

## Words

Ad Swipe File words follow its tools (`run`, `breakdown`, `brand_patterns`, `visual_format`, `hook_tactic`, `board`, `saved ad`, `followed brand`). Strategy layer on top:

**Anchor**: the one pain or desire a concept is built on, named precisely ("wakes at 3am and can't get back to sleep", never "sleep issues"). One anchor per concept.

**Persona**: a group sharing the anchor and a life context: role, routine, constraints, what they tried. Two groups are one persona when an ad tells them the same story. Not a demographic or broad audience label.

**Trigger moment**: the filmable event (where, when, who, consequence) when the anchor becomes urgent and moves the persona one awareness stage: problem named (unaware to problem aware), decides to fix it (to solution aware), current fix fails or product appears (to product aware), reason to act now (to most aware).

**Angle**: the argument the ad makes for this product, for this persona, in this moment. Usually one product truth.

**Reason to believe**: why the angle's claim is true (mechanism, spec, demo, number, review, authority, guarantee).

**Offer statement**: anchor, persona, trigger moment and angle collapsed into one or two sentences of what the product does for this person now, in their words (not a tagline or commercial discount).

**Mechanic**: how the ad makes the viewer arrive at the point between hook, visual and story (`list_ads` filters by `mechanic`, up to two per ad; for one ad, read its move from `breakdown.structure_line`, `remix_spec.structure`, and `breakdown.scenes`).

**Funnel job**: `close` (finish decision inside the ad), `click` (open one loop, hand explaining to the landing page), or `sort` (help viewers self-select across use cases).

**Concept**: anchor + persona + awareness stage + trigger moment + angle + offer statement + mechanic + format + hook. Missing a step means it is an idea, not a concept.

**Awareness stage**: `unaware`, `problem-aware`, `solution-aware`, `product-aware`, `most-aware`.

**Hook**: first spoken line, first visual, first on-screen text read together (`list_hooks` for tactics).

**Visual format**: production shape (`list_visual_formats` for slugs, `get_format` for how to tell and build).

## Tools by job

| Job | Ad Swipe File tools |
| --- | --- |
| Own brand | `get_my_brand` (read before writing hooks, concepts or briefs), `update_my_brand` (when asked; show rewritten notes first) |
| Find references | `search_library`, `list_ads` (`niche`, `visual_format`, `hook`, `season`, `awareness`, `mechanic`, `offer_type`, `talent`, `status`, `min_days`, `active_month`, `exclude_brand`, `followed`, `sort`: `most_shown` / `longest_running` / `most_variants`, `fields` for strategy tags on cards) |
| One brand | `list_ads` with `brand` (`brand_patterns`, `brand_mix`), `get_brand`, `list_brands` |
| Every followed brand | `list_ads` with `followed: true` and `per_brand` |
| Read ads | `get_ads` (up to 25/call; `compact: true` for list cards at 1 call per 10), `get_ad` (`breakdown.structure_line`, `breakdown.scenes`, `why_it_works`, `signals`; `compact: true` omits `make_yours`, `breakdown.remix`, `remix_spec.scenes`) |
| Remake an ad | `get_ad` without `compact`: `remix_spec` (`structure`, `modes`, `script`, `scenes`) and `make_yours.template` |
| A brand's weeks | `list_brand_activity` (`weeks` 1 to 12; `ad_ids` for `get_ads`) |
| Vocabularies & trends | `list_visual_formats`, `get_format`, `list_hooks`, `list_niches`, `get_trends` |
| Brand by site / Similar | `get_brand_by_domain`, `find_similar_ads` |
| Competitors | `follow_brand` (a library brand's slug or name; a brand the library lacks follows nothing and the answer points to `adswipefile.com/app/track`), `list_followed_brands`, `list_followed_ads`, `unfollow_brand` |
| Keep references | `save_ad`, `set_ad_note`, `create_board`, `add_ad_to_board` (takes `board`, not `board_id`), `list_saved_ads`, `list_boards`, `share_board`, `unshare_board` |
| Briefs | `write_brief` (`![Brand · label](ad:<id>)`; edits pass `base_version` and `base_at`), `set_brief_properties` (`status`, `owner`, `brand`, `niche`, `board_id`), `set_brief_status`, `list_briefs`, `get_brief`, `list_brief_versions`, `restore_brief_version` |
| Workspaces | `list_workspaces`, `switch_workspace` (moves this connection only), or pass `workspace` |
| Gap report & calls left | `submit_feedback`, `get_usage` |

## Writes

- Make writes only when the user asks or agrees. Each lands in the same workspace: Briefs, Boards, Saved, Track (`adswipefile.com/app/track`), or Your brand. Say where, with the returned `url`.
- If a write tool is unavailable or refused on a read-only connection, never dead-end the turn: deliver the full brief, concepts or notes in the reply and tell the user to reconnect Ad Swipe File and approve write access if they want to save to their workspace.
- Strategy outputs (maps, personas, concepts, scripts, learnings) go in the reply or a file when supported.
