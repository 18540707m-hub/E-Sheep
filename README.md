# Dream Atlas

A private-first, installable dream journal. It lets a person record dreams in text or audio, build a relationship map themselves, and invite AI to ask questions about one chosen relationship after they have created it.

## Current app

- Text entry or local voice recording; the saved opening view can be text or voice.
- **Export local copy** downloads a JSON file in the current browser. It includes written dreams, relationships, settings, reflections, and voice recordings. The export is unencrypted and is not uploaded by the app.
- Dreams and audio are saved in browser IndexedDB on the current device.
- The Diary local viewer can export notes assigned to the **Dreams** group as an unencrypted JSON file. Use **Import Diary dreams** here to transfer that file into Dream Atlas. The transfer is a manual file download/upload between the two local apps; it does not upload notes to a server. Re-imports skip Diary note IDs already imported.
- Each dream can have user-defined comma-separated categories. Filter the list by category; imported Diary groups are kept as categories.
- The user creates every map relationship. The app never auto-links dreams.
- AI reflections are switched off by default and have a global on/off control. They never run in the background; turning them on only makes the explicit invite button available.
- After at least two dreams and one user-created link, the user can explicitly invite AI to ask grounded questions about that link.
- The AI endpoint accepts exactly two written dream notes and the user's link. It does not receive recordings and cannot create, edit, or rename links.
- Each dream has an unchecked opt-in control for future cross-user matching. That choice is stored locally; no profile or dream data is currently uploaded to a matching service.
- src/topos.js contains the matching and clustering functions for use when an opt-in matching service is added.
- The app shell can be installed as a PWA and cached for offline use. AI needs a deployed API endpoint and an internet connection.

## Run and deploy

The static app can be served from the repository root. For local development, use an HTTPS-capable static/serverless dev platform; microphone access is generally restricted to secure contexts.

The AI route is a Vercel-style serverless function at api/reflect.js. A GitHub Pages workflow publishes the static app shell. GitHub Pages cannot run the serverless AI route. To enable AI, import the repository into Vercel with the repository root as the project root. In Vercel open **Project → Settings → Environment Variables** and add the secret below:

- OPENAI_API_KEY as a server-side environment secret.
- Optionally OPENAI_MODEL; the default is gpt-6-luna.

Never put the API key in index.html, src/main.js, or another browser file. GitHub Pages can host the static shell, but it will not run this api/ function; use a serverless host for AI.

Before making the API public, add authentication and server-side rate limiting. This first endpoint is a prototype endpoint, not an authenticated production service.

## User flow and privacy boundary

1. The person writes or records a dream.
2. They add their own labels and choose whether this dream may contribute feature labels to future matching. Opt-in is off by default.
3. They manually link two dreams and choose or name the relationship.
4. They select a link and deliberately invite AI. A confirmation dialog identifies the written notes and labels that will be sent. Audio is never sent.
5. AI returns questions only. The person may answer, disagree, or leave them unanswered. The map remains unchanged.

Browser storage is local to that browser profile and is not encrypted by this app. **Export local copy** creates an unencrypted file on the device; the export action makes no network request and does not call the AI endpoint. Keep the file private. Import, encrypted backups, accounts, and syncing are future work. Clearing site data or changing devices can remove or strand saved dreams.

## Matching model

The initial algorithm is a **contextual, sheaf-inspired compatibility model**.

A dream feature record may contain values in contexts such as motifs, feelings, places, figures, and narrative roles. compareDreams compares only contexts where both records contain observations. It uses weighted Jaccard similarity within each shared context; empty contexts are treated as unknown, never as a mismatch. Coverage discounts a high score supported by only a small fraction of contexts. At least two contexts must contain shared values before a dream pair is eligible.

~~~text
local_similarity = weighted_mean(context_similarity)
coverage         = shared_context_weight / total_context_weight
dream_score      = local_similarity * sqrt(coverage)
eligible         = at_least_two_shared_contexts
                   and dream_score >= threshold
~~~

compareUsers uses only dream records with shareForMatching === true, computes best dream matches in both directions, and averages the two directions so an account with many dreams cannot dominate merely by volume. Raw narrative text and audio are not needed by these functions. clusterUsers uses complete-link merging: two groups merge only when every cross-group user pair meets the threshold. This reduces long similarity chains where A resembles B and B resembles C but A does not resemble C.

The threshold and context weights are starting heuristics. They need calibration against user judgments and a consented evaluation set before the app should make strong claims about matching quality.

## Category and sheaf interpretation

The formal direction is to define a small site (C, J):

- Objects of C are scopes of dream observations, such as a whole dream, its imagery, or its emotional sequence.
- Arrows represent restriction or projection from a broad description to a more focused context.
- A coverage family in J says which local scopes together count as covering a broader scope.
- A sheaf F assigns observations to each scope and restriction maps to arrows. The sheaf condition says compatible local observations that agree on overlaps can be glued to a consistent broader section.

For now, the app stores user-authored graph edges and the algorithm compares feature sets by context. It does **not** construct the category of sheaves Sh(C,J), define a Grothendieck topology, verify restriction-map laws, or prove the sheaf gluing condition. Calling the current matching code a full topos implementation would overstate what it does.

A next formalization step is to agree on the context site and coverage rules, then define which user-confirmed dream relations count as local sections and what evidence is sufficient for gluing. The AI questions can help the person inspect a possible gluing, but they do not perform it.

## Files

- index.html — responsive app interface, Diary import control, and local consent dialog.
- src/main.js — capture, local Diary import/export, category grouping, human-authored mapping, opt-in labels, and invited AI flow.
- src/db.js — local IndexedDB journal storage.
- src/topos.js — dream comparison, user matching, and complete-link clustering.
- api/reflect.js — server-side OpenAI Responses API call; returns questions only.
- sw.js, manifest.webmanifest, assets/icon.svg — installable offline shell.
