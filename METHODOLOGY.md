# Methodology — Saturday 28 November 2026 front page

## The question every story had to pass

Did it happen, or was it first reported, on Saturday 28 November 2026?
Anything else was left out — and the strongest of the left-outs are named
in the DATE CHECK footer with their true date, so the date discipline is
visible on the page itself.

## The 13 leads

1. **Kunar school blast, 10 killed, 110 wounded** — AP, BBC, CNN. A blast
   beside a school in Andar Ser, Asadabad, at about 10:00 local (05:30
   UTC), blamed on a mining-explosives depot; most victims children.
2. **US disables the Pacific Archer in the Gulf of Oman** — CENTCOM,
   Reuters. Precision munitions disabled the propulsion of a ship accused
   of running the Iran blockade; the second such US action. Iran claims it
   shot down a recon drone over Hormuz; the US denies Iran's claim of
   striking the USS Abraham Lincoln.
3. **Spain votes Sunday** — El País, Reuters. The election is Sunday 29
   November, so the page says "votes Sunday", never a result. PP ~31%,
   PSOE ~29%, Vox ~18%; PP+Vox past 176 of 350 seats.
4. **Russia claims 1,246 drones downed** — Reuters, Ukraine's Air Force.
   A record claim, **not independently verified**, so the headline says
   "Russia claims" and the badge is CLAIM. Ukraine says 162 launched, 141
   downed or suppressed; 9 killed in Ukraine, 7 in Nizhyn.
5. **Taiwan votes; China sends warplanes** — the Guardian, France 24,
   SCMP, the CEC. KMT holds Taipei and New Taipei; DPP wins at least 9 of
   22 races, its best in a decade; the nuclear referendum passed
   (7,197,135 yes vs 4,425,494 no, provisional); China sent 33 warplanes
   and 8 warships.
6. **Israeli strike kills two MSF guards** — France 24, BBC. Late Friday,
   outside an MSF clinic in Gaza City; MSF staff deaths in Gaza now 17.
   The IDF says the men were Hamas members posing as aid workers; MSF
   rejects that, the WHO condemns the strike. Both sides are on the page.
7. **Myanmar wedding strike kills about 20** — Al Jazeera, SCMP. An
   airstrike on a wedding venue in Moe Bye, Shan State; children among the
   dead. A "30 killed" figure circulating mixes this strike with the
   Mrauk U market strike and was not used.
8. **Houthis and Saudi trade strikes** — Africanews, Middle East Eye.
   Saudi defences destroyed a Houthi cruise missile aimed at Riyadh (the
   third weapon type in 72 hours) and intercepted a ballistic missile
   aimed at southern Saudi Arabia; Saudi strikes on Sanaa wounded at
   least 15; an armed group boarded a cargo ship off Yemen.
9. **Labor loses Victoria after 12 years** — the Guardian. The
   Liberal-National Coalition wins a majority in Melbourne; Premier Ben
   Carroll concedes and loses his own seat; Jess Wilson becomes the first
   woman to win the premiership at an election.
10. **Falklands oil drilling goes ahead** — BBC, MercoPress. The
    International Tribunal for the Law of the Sea votes 18–3 that it lacks
    jurisdiction, rejecting Argentina's bid to halt the Sea Lion project;
    Milei says it is not the last word and announces arbitration.
11. **Germany passes a record €556bn budget** — El País, CNBC. The
    Bundestag votes 317–260; €210.4bn of new borrowing, the second-highest
    since WWII; the largest defence spending since the Cold War.
12. **Kenya cult leader convicted over 123 more deaths** — Al Jazeera,
    BBC. Paul Mackenzie is convicted of the manslaughter of 123 followers
    in Malindi; 29 followers are convicted too. He is already serving 200
    years for the murder of 191.
13. **Uganda starts Africa's first mRNA Ebola vaccine trial** —
    Africanews, Al Jazeera. The Uganda Virus Research Institute with
    Moderna, against Bundibugyo Ebola, after the Congo outbreak; no
    licensed vaccine exists for this strain.

## The 20 ALSO stories

Brent crude settling at $95.44; the US storms and the Macy's parade held
on Saturday; UK energy bills rising 26% in January; El Niño floods
killing 34 in Ecuador; Netanyahu offering a rotating premiership; the US
blaming North Korea for the $6.3bn crypto theft; Wall Street rebounding;
Zelenskyy calling the Trump–Putin "friendship" strange; EU leaders
failing to agree the 2028–34 budget; Putin unveiling a new
nuclear-powered submarine; Baghdad moving to control Kurdish oil; Costa
Rica barring UN rapporteur Francesca Albanese; Japan's births rising for
the first time in 11 years; the UK pensions department hit by a
cyber-attack; OpenAI countersuing Apple; South Korea breaking ground on
an AI data centre; USC routing UCLA 45–10 at the Rose Bowl; the IDB
pledging $10bn for Peru; Guinea creating a Simandou wealth fund; tens of
thousands rallying in Tbilisi.

## What was left out, and why

The DATE CHECK footer names thirteen stories that were tempting but belong
to another day: the EU summit split (27 Nov), the Shanghai rally
(27 Nov), the Norse Atlantic bankruptcy (27 Nov), the Argentina printing
ban (26 Nov), the Kuwait drone strike (26 Nov), the Jazan refinery strike
(26 Nov), the Cairo tanker fire (25 Nov), the Air Force cloud breach
(27 Nov), the UN hunger hotspots (27 Nov), the S&P France outlook cut
(27 Nov), the Ebola 12,021 figure (27 Nov), the Thanksgiving games
(26 Nov) and the Macy's parade postponement (26 Nov). Two more were
dropped as unverified: "Iran closed the Strait of Hormuz" and "the US
plans new reciprocal tariffs", both traced only to a single weak briefing.

## The drawing

The page is drawn entirely in code (Python 3, Pillow, Liberation fonts):
masthead, region chips, UTC timeline, thirteen illustrated cards, the
numbers box, the ALSO list, a dotted world map with numbered pins, and
the date-check footer. This entry is the second test in a two-day
experiment: the Nov 27 page was words only; this one gives every lead a
rich scene — one dominant flat silhouette and one big labelled figure
(the school and its "10 KILLED", the tanker and "SHIP DISABLED", the
ballot box and "VOTES 29N", the drones and "1,246 · CLAIM", and so on) —
so the picture still reads when the page is shrunk to about 300px. The
finished picture was read back at full size and at 300px before
submission; the read-back caught the source line running under the
certainty badge on two cards, which was fixed and re-checked.

## Consistency

Every number on the page agrees with itself: 10 killed and 110 wounded
in Kunar, 1,246 claimed drones, 9 killed in Ukraine, 2 MSF guards and 17
staff deaths, about 20 at the wedding, €556bn and 317–260, 123
convictions, 18–3, 33 warplanes and 8 warships, 34 flood deaths. The
region chips sum to the story total (Europe 10, Middle East 5, Americas
7, Asia 6, Africa 3, World 2 = 33). The timeline carries eight UTC
moments from the day's own stories. The Falklands story is filed under
Europe because the ruling was handed down in The Hague; Victoria is
filed under World, as New Zealand was the day before.
