# Affordance / portal types — priority exploration

**Date:** 18/12/2026  
**Status:** Jonathan priority for research/exploration. **No breakthrough claimed.**  
**Question:** Is there already a HoTT / type-theoretic account of Gibsonian
affordances — relational action possibilities — or a nearby construction from
which one can be assembled? If not, is an “affordance type” a genuine new type
former, or is it better expressed through existing families (echo types,
epistemic warrant types, choreographic types, capability/authority types,
modal types) in a way that changes how we think, as echo types do?

## Origin in conversation, 18/12/2026

Jonathan started from Kenneth's bounded position: unlike an ordinary program,
for which a forbidden path may simply not exist, a neural/agent familiar must
often recognise that a possible “door” is present, know something about what
lies beyond it, and nevertheless not go through because authority has not been
given. That suggested a second Kenneth-inspired type beside the original
unsectioned echo / hand-up type: a **portal type**.

Working gloss: a portal is not merely an opening. It bundles, from a
standpoint, some combination of:

- appearance / signifier of a possible crossing;
- whether a room / target exists at all;
- whether the agent can inspect what is beyond;
- whether the agent can physically / computationally cross;
- whether the agent is authorised to cross;
- whether crossing is worth doing;
- whether the apparent opening is real, hidden, false, distorted, nested, or
  deliberately deceptive;
- what other entrances may exist, known or unknown.

This is close to conation: action possibilities are perceived relative to an
agent's body/capabilities, needs and standpoint, not as properties of an object
alone. It may be a substantial step needed for conative machines, but that is a
hypothesis to test, not a result.

## Portal taxonomy developed in conversation

Three rooms must be kept separate in the basic example, otherwise an open door
trivially solves the closed-door problem.

1. **Open portal** — can inspect and can cross; decision is the agent's.
2. **Closed opaque portal** — cannot cross and cannot inspect; authority limit
   is in front of the agent, contents opaque.
3. **Transparent portal** — cannot cross, but can inspect contents, wholly or
   partly. Keyhole / cat-flap / dog-flap variants: inspection aperture too
   small for entry.

Further distinctions:

- **No room behind the door.** A transparent “door” revealing nothing is
  equivalent, from that standpoint, to a wall: an illusory door.
- **False door with a real room elsewhere/behind.** The room may exist and even
  be known to exist, while this apparent portal can never be opened by any
  authority; it is a wall resembling a door.
- **Other entrances.** A room may objectively have one entrance or many;
  entrances may afford inspection, crossing, both, or neither. From outside,
  the agent may know of other doors, see some but not all, see none within the
  visible scope, or discover another route only by a different pathway.
  Access to the room and knowledge of its contents are different questions.
  Seeing another apparent portal inside does not by itself give access to it,
  knowledge of its authority, or a route to stand before it.
- **False affordance / false signifier.** A surface may look portal-like from a
  standpoint either accidentally or by deliberate design. Appearance of
  portalness is not portalness.
- **Honeypot / tarpit door.** A deliberately compelling false or intractable
  opening wastes the agent's time/resources, delays it, and may expose it to
  detection. Jonathan's RSA-lock analogy: a naive thief treats an intractable
  lock as an ordinary pickable lock and obsesses until caught. Cost,
  tractability and opportunity cost therefore belong in the account, not only
  possibility.
- **Distorting / misleading medium.** Open, transparent and keyhole portals can
  all present a distorted or fabricated view: on approach or entry, the room
  differs, entry fails, or there was never an opening. Perspective-art chasm
  crossed by an animal: impossibility was an artefact of standpoint.
- **Blind spot in an otherwise accurate view.** A small opaque occlusion inside
  a transparent portal deliberately or structurally hides part of the room.
  Provisionally: same family as distortion, opposite polarity — not a fake
  opening, but a real view with a designed omission. Whether truly equivalent
  to distortion or a distinct case remains open.
- **Nested portals.** Doors within doors, e.g. dog flap in a main door; each
  level has its own inspection/crossing/authority profile.
- **People / agents on the other side.** Zero, one, or many occupants was
  raised, then set aside for the door taxonomy itself; it will matter later
  (watching, inviting, blocking, deceiving, joint action).

Initial dimensions to separate, rather than collapse into “can / cannot”:

| Dimension | Question |
|---|---|
| Presence | Is there a portal? Is there a room/target? |
| Signification | Does it look like a portal from this standpoint? |
| Inspection | Can the agent see/know contents, how much, how faithfully? |
| Capability | Could this agent, with its body/tools, cross? |
| Authority | May this agent cross, under whose warrant? |
| Tractability / cost | At what time, resource, risk and opportunity cost? |
| Conative worth | Is crossing wanted / worth it for this agent now? |
| Fidelity | Is the presented view accurate, partial, distorted, fabricated? |
| Intent | Accidental resemblance, designed signifier, deception, honeypot? |
| Topology | Other entrances? Nested portals? Routes to stand before them? |
| Standpoint/time | For whom, from where, when; how does the profile change? |

## Prior art found, 18/12/2026 bounded search

Searches run: HoTT + Gibson affordances; dependent/type theory + affordance
formalisation; exact “affordance type” in programming; capability/access and
inspection vs access; false/hidden affordance and Norman signifiers; modal /
epistemic type theory; honeypot/decoy. One search result set was flagged by a
safety check and was not acted on; honeypot material below is Jonathan's own
analogy, not sourced from that result.

### What was not found

- **No standard HoTT “affordance type” found** in these searches, and no
  established HoTT treatment of Gibsonian relational action possibilities.
  This is a bounded negative search result, not proof of absence. Deeper
  literature search (modal HoTT, synthetic topology/geometry, interaction /
  game semantics, robotics type systems) is still owed before any novelty
  claim.

### Gibson and design lineage

- J. J. Gibson: affordances are what the environment offers the animal, for
  good or ill; complementarity of animal and environment. Relational: a step,
  gap, surface or handle affords different actions to differently embodied /
  capable agents. Affordance can exist unperceived; needs/goals affect
  attention, not, on Gibson's account, the affordance itself.
- Donald Norman carried affordance into design as perceived action possibility,
  later separating **affordance** (actual possibility) from **signifier**
  (perceivable cue communicating it). This split is directly load-bearing for
  portal types: false door = signifier without affordance; hidden door =
  affordance without signifier.
- William Gaver's widely used split: **perceptible** (exists and apparent),
  **hidden** (exists, not apparent), **false** (apparent, does not exist),
  plus correct rejection (neither). Portal taxonomy extends this with
  inspection vs crossing, authority, fidelity, cost and topology.

### Formalisation attempts outside HoTT

- Shaw, Kinsella-Shaw & Mace (2018), “Affordance Types and Affordance Tokens:
  Are Gibson's Affordances Trustworthy?”, *Ecological Psychology*,
  DOI 10.1080/10407413.2018.1508353. Note: “types” there means indefinite
  abstract affordance types vs definite tokens/instances, reconciling Gibsonian
  stability with Chemero & Turvey's context-dependent “quicksilvery”
  affordances; process of possibilities → potentialities → actualising actions.
  Not type theory, but the type/token and stability/context tension must be
  answered by any formal account.
- “Towards a logic of affordances” (arXiv HTML found in search): affordances as
  ternary relations among actor, object and environment, using Pawlak
  information systems / rough sets; crisp and rough affordances, modal and
  approximation operators. Nearest formal-logic neighbour found.
- “Reality of Affordances: A Category-Theoretic Approach” (OSF PDF found in
  search): affordances as both relational and resources, formalised via natural
  transformations between functors read as perspectives; aims to resolve
  relational vs invariant/resource readings. Nearest category-theoretic
  neighbour; relevance to HoTT internal language / fibration reading to assess.
- MIT Press Open Encyclopedia of Cognitive Science, “Affordances” (2024):
  Gibsonian direct perception; Turvey et al. dispositional properties of
  objects paired with animal **effectivities** (e.g. climbable + ability to
  climb). Effectivity pairing is a useful formal handle: portal affordance may
  be a dependent pair of environment disposition and agent effectivity.
- Robotics/UI uses of “affordance types” found are taxonomies/classes (command,
  gestural, ambient, navigational, directional, data-entry; visual/touch/push/
  object class hierarchies), not type-theoretic type formers. Useful engineering
  vocabulary, not prior art for a HoTT construction.

### Neighbouring formal machinery

- **Capability / access control:** designation vs authority; object capabilities
  as unforgeable references carrying bounded rights; ACL vs capability;
  ambient authority; attenuation, delegation, revocation. Covers “may cross”
  and “holding the key”, but not Gibsonian perception, signifier fidelity,
  inspection-without-entry, or conative worth.
- **Epistemic / modal logic and modal type theory:** knowledge operators,
  accessibility relations between worlds/states, standpoint-relative
  indistinguishability. Covers inspection/knowledge and partial view, but
  accessibility there is epistemic, not physical/authorised crossing; conflating
  the two accessibility relations is exactly a portal-type hazard.
- **Echo types (Jonathan/Kenneth):** projection from full situation to presented
  view; fibre contains real portal, false door, honeypot, distorted room,
  hidden entrance etc. that observation cannot tell apart; no section back
  without a receipt/warrant. False/hidden affordance may be echo-fibre
  phenomena rather than a new primitive.
- **Epistemic warrant types:** who is entitled to claim “this is a door / room /
  safe to cross”, from what standpoint, on what evidence.
- **Choreographic types:** order of inspect → authorise → cross → discover;
  some orders destroy evidence or spring the honeypot; multi-agent doors.
- **Session / interaction types:** protocol of attempted crossing, refusal,
  inspection messages; likely engineering neighbour, not yet searched deeply.
- **Trope / secret types, OND:** inspection aperture as controlled disclosure;
  transparent door that must not leak more than its warrant.

## Working hypothesis, not a claim

An affordance/portal “type” may not be a new primitive type former. It may be
a dependent family / record over agent, standpoint, environment and action:

```text
Portal (agent : Agent) (standpoint : Standpoint) (target : Target) : Type
  = Σ (signifier : PresentedOpening)
    × (room? : Maybe Room)
    × (inspect : InspectionProfile)      -- none / partial / faithful / distorted
    × (cross : CrossingProfile)          -- impossible / possible / costly / intractable
    × (authority : Warrant)              -- none / held / delegable / revocable
    × (fidelity : View ≃? Room)          -- equivalence, partial map, fabrication
    × (cost : Resource) × (worth : ConativeValue)
    × (topology : OtherEntrances) × (intent : Accidental | Designed | Deceptive)
```

with echo fibre over the projection to `signifier` alone: many incompatible
portal realities present identically. The research question is whether this
record merely packages known distinctions (useful engineering) or whether the
relations between its fields have type-theoretic content — e.g. transport
across standpoints, equivalence of portals, truncation of inspection,
composition of nested portals, sheaf gluing of partial views from several
doors — that a flat record misses.

## Priority exploration plan

1. **Literature sweep proper:** modal HoTT, synthetic topology, game/interaction
   semantics, session types, robotics affordance formalisms, ecological
   psychology formal models (Chemero, Turvey, Shaw), Norman/Gaver, capability
   security, dynamic epistemic logic. Record exact absence/presence; no novelty
   claim until done.
2. **Concept isolation:** separate can / may / can-see / looks-like / worth-it /
   costs-too-much; test each pair for collapse with counterexamples from the
   taxonomy above.
3. **Small formal slice (Agda, based-on-lane rule):** three-room model; open /
   closed-opaque / transparent; false door and hidden door as echo-fibre
   points over one signifier; prove no decoder from signifier to crossing
   authority; receipt/warrant as pinned fibre point. Mutants must fail.
4. **Composition tests:** nested portals, two doors one room, partial views
   gluing or failing to glue, standpoint change as transport, honeypot cost as
   resource/tropical quantity.
5. **Conation link:** affordance perceived relative to needs/capabilities;
   animal “voting with feet” as portal selection evidence; keep affect,
   cognition and conation separate.
6. **Atlas placement:** candidate node near echo fibre, epistemic warrant,
   invariant-path, trope safety, capability/authority; speculative edges
   labelled speculative until the formal slice exists.

## Sources consulted in search results

- Gibson / Norman / Gaver summaries and false/hidden affordance:
  https://agentconcepts.io/concepts/affordance ;
  https://uxkb.fuguux.com/wiki/affordance/ ;
  https://learnings.n14n.dev/plans/philosophy-for-software-engineers/07-affordances-and-interface-design/
- Shaw et al. 2018, DOI 10.1080/10407413.2018.1508353 (search result:
  https://www.academia.edu/111355359/Affordance_Types_and_Affordance_Tokens_Are_Gibson_s_Affordances_Trustworthy)
- Towards a logic of affordances: https://arxiv.org/html/2512.05214v1/
- Reality of Affordances, category-theoretic: https://files.osf.io/v1/resources/52nzd_v2/providers/osfstorage/67cc1f80684c41223ec9c110?format=pdf&action=download&direct&version=1
- MIT OECS Affordances: https://assets.pubpub.org/ffo6u8xzz62itbc1twth7eij2i55gfs6.pdf
- Capability/access neighbours:
  https://compsec.kisp-lab.org/Memory-Safety-Webbook/access-control-and-capabilities.dc.html ;
  https://people.mpi-sws.org/~dg/papers/csf16-caps.pdf
- Epistemic modal logic: https://ncatlab.org/nlab/print/epistemic+modal+logic

Search-result level only; full texts not yet read. Verify bibliographic details
before citing anywhere public.
