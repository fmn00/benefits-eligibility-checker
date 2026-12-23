# RuleTrace: Benefits Eligibility Checker

Works out who qualifies for food programs, shows the law behind every figure, and finds everyone who was paid wrongly when a rule turns out to be wrong.

<a href="https://github.com/fmn00/benefits-eligibility-checker/issues/new?template=request-access.yml"><img src="docs/request-access.svg" height="44" alt="Request access to the code"></a>

![A household: the old answer, the new one, and the regulation behind each step](docs/household.png)

## The problem

Benefit rules change every year, and each change is typed into a system by hand. One wrong number underpays families for months. Fixing the number is easy. The hard part is what comes after: who was affected, in which months, what are they owed, and what did we know at the time?

RuleTrace keeps every answer together with the rule and the facts that led to it.

## What it does

1. **Three federal programs, real rules.** SNAP, school meals and WIC, with the published 2026 and 2027 numbers for the 48 states and D.C. Each number names its source.
2. **Shows its work.** Every decision opens into its steps, and each step links to its section of the Code of Federal Regulations.
3. **Tries a change before it happens.** A draft runs against every household first: who gains, who loses, by how much, month by month. Nothing is saved.
4. **Re-checks everyone when a rule is corrected.** Past months included. It says what each family is owed, and flags anyone whose answer went down for a person to look at.
5. **Follows one change into the next.** Losing SNAP can end WIC eligibility, but school meals already approved stay free until June. A fifth birthday ends WIC without anyone typing.
6. **Writes the letter** in English or Spanish: the answer, the reason, the amount owed and how to appeal.
7. **Lets anyone check for themselves.** A public page, in both languages, that calculates in the visitor's browser. Nothing they type leaves the device.

![After a correction: 1,500 households re-checked, and what is owed](docs/run.png)

This is a demo project. The rules are real. Every household is invented, and so is the typing mistake the demo starts with. It is not affiliated with any agency and is not advice about anyone's benefits.

## Engineering notes

**Rules are data, in a small language built for them.** A rule is a line such as `ceil_dollar(net_income * 30%)`. It is parsed, type-checked and compiled before it can be saved. It cannot loop, call out or reach anything but the household's facts. Mistakes are reported by step: *net_income: "round_dolar" is not a function*.

**Rounding is never silent.** Numbers are exact, not floating point. A result that needs rounding is refused until the rule says which way to round.

**Every decision can be replayed.** A decision stores the exact rule version and facts it used. "Prove it" calculates all of them again, including replaced ones, and compares every step.

**Nothing is edited.** Rules, facts and decisions are versioned by month. A correction is a new row, and database triggers refuse updates and deletes, even from the table owner.

**The engine is trusted to calculate, not to choose.** A separate account writes decisions, and no staff password can. The database checks for itself that each decision used the rule and facts in force that month.

**Publishing during a re-check is safe.** Work calculated under an older set of rules is thrown away and redone. Runs can stop, resume, or be shared by several workers.

**Two people for every rule.** Whoever last touched a draft cannot publish it.

**Speed.** 1,500 households, 3 months and 3 programs re-check in under 2 seconds on a 2-core machine, 20,000 in about 36.

**How it is tested.** 63 tests. The SNAP rules are written a second time in plain integer arithmetic, and both versions must agree on 20,000 random households. The income tables are recalculated from the federal poverty guidelines to catch typing mistakes. A dry run has to predict the real run to the dollar. The browser test walks through the app as each role and scans 18 screens with axe.

## Limits

- Not covered: work requirements, immigration status, student rules, homeless shelter costs, first-month proration, utility allowances, and broad-based categorical eligibility, which most states use to allow higher incomes. Alaska, Hawaii and the territories have other numbers.
- A real agency would add its state's options as rule versions, and have its policy staff check every line.
- It calculates what is owed. It does not issue payments or recover them. Letters mention money owed, not money overpaid, because that needs its own notice and process.
- The engine account belongs to one agency.
- Closing the page pauses a long re-check until someone opens it again. A real deployment would run it from a scheduled job.
- The tests use the local stand-in for sign-in, not Supabase's hosted service.

[Accessibility report](docs/accessibility.md): what was tested for WCAG 2.1 AA, and what was not.

## See the code

The code is private. I give access to people who ask.

1. [Request access](https://github.com/fmn00/benefits-eligibility-checker/issues/new?template=request-access.yml) and say who you are and what you need it for. The form is public, so if you would rather not say it here, write to [frrkh00@gmail.com](mailto:frrkh00@gmail.com).
2. I read every request myself. If I approve it, you get an invitation to a private copy that you can read and run.
3. Access is for evaluation. Using it in a product or a business needs a license.

**You can also** buy it, license it, or have me build a version for your company. Write to [frrkh00@gmail.com](mailto:frrkh00@gmail.com).

Copyright © 2026 Farrukh Muhammad Nasir. All rights reserved. See [LICENSE](LICENSE).
