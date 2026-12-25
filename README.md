# CategoryCubeReceipt

[配布ZIPをダウンロード](./CategoryCubeReceipt-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


**Offline audit and minimum approved repair for pandas 2.2.3 categorical groupby reporting.** MIT · Python 3.10+ standard library planner; optional existing pandas 2.2.3 for real consumption.

日本語（配布ZIP内: `README.ja.md`） · Sources and validation（配布ZIP内: `VALIDATION.md`）

## Why

A categorical cube can display a "zero" group that represents no input rows. In pandas 2.2.3, with multiple categorical groupers and observed=False, a newly materialized empty combination can get sum=0 even with min_count=1. An actually observed group with all-null measures returns NA instead; a real group whose values cancel to zero is distinct again. Category schema changes can turn ordinary non-null labels into missing values, and dropna can silently exclude those rows.

This planner distinguishes absent groups, empty scaffolds, observed all-null rows and observed values; records exact row membership and whether a missing grouping code comes from a raw null or an outside-domain category. It finds minimum authorized category additions and reporting-setting changes that meet selected old display/binding/route requirements while protecting all other candidate results. No row is added, removed, or edited.

## Quick start

    python category_cube.py plan examples/phantom-zero-strict/contract.json --output reviewed.json > receipt.json
    python category_cube.py check examples/phantom-zero-strict/contract.json reviewed.json > checked.json

In the example, the intended old two-dimensional cube uses a strict minimum-count mask. Candidate pandas 2.2.3 native sum yields 0 for empty A/Y and B/Y even though min_count=1. The smallest permitted repair is sum_policy=strict. Actual observed zero sums and all other protected cells/rows remain unchanged.

If pandas 2.2.3 is already installed:

    python pandas_check.py examples/phantom-zero-strict/contract.json reviewed.json virtual --output native-review.json

The optional consumer executes the exact proposal using real Pandas Categorical, groupby size/count/sum, and (if strict) a count mask. It verifies its actual group and row results against the pure plan before returning output. It refuses other Pandas versions, missing packages or a mismatched proposal; no install or network is performed.

Exit code plan/check: 0 ready/no-op, 2 hold, 1 invalid contract/proposal/IO. Hold emits no proposal. Reviewed settings on hold are diagnostic only. --output exclusively creates a file; use new output paths because shell stdout redirection can itself overwrite. check recomputes the exact deterministic minimum proposal and compares contract SHA-256 and JSON types. The optional consumer accepts only a ready proposal.

## Contract

Example:

    {
      "profile":"pandas-2.2.3",
      "dimensions":["region","type"],
      "old":{"categories":{"region":["A","B"],"type":["X","Y"]},
             "observed":false,"dropna":true,"min_count":1,"sum_policy":"strict"},
      "candidate":{"categories":{"region":["A","B"],"type":["X","Y"]},
             "observed":false,"dropna":true,"min_count":1,"sum_policy":"native22"},
      "allowed_settings":{"sum_policy":["strict"]},
      "allowed_additions":{},
      "scenarios":[{
        "id":"report",
        "rows":[{"id":"r1","keys":["A","X"],"value":3}],
        "restore_groups":[{"key":["A","Y"],"mode":"binding"},
                          {"key":["B","X"],"mode":"binding"},
                          {"key":["B","Y"],"mode":"binding"}],
        "free_groups":[], "restore_rows":[], "free_rows":[]
      }]
    }

- Dimensions are one to three unique ASCII IDs. Every configuration supplies ordered category label lists by dimension. Categories are unique exact strings, including empty string and literal "NaN"; actual null is never a category. No normalization; labels ≤64 Unicode scalars /256 bytes, no control chars/surrogates. Category arrays can be empty. Every row has a stable unique ID, one string/null key per dimension, and a nullable integer measure. Values are bounded ±1,000,000,000 so sums remain exact. Same raw rows are used across old/candidate and every considered repair.
- All groupers are constructed as Categorical and the measure as nullable Int64. Grouping explicitly specifies observed, dropna, sort=True (indexed group result). The audit ignores output row order. Unknown non-null labels are cast to missing code -1, as native Pandas does; route records distinguish raw-null / outside-domain / category and included/excluded.
- observed=true returns actual groups; false expands the product of declared categories plus per-dimension missing keys present in that effective data when dropna=false. dropna=true excludes any row with a missing effective key. min_count is 0..4. native22 is the observed Pandas 2.2.3 behavior: zero fills multi-categorical unobserved combinations; one categoric grouper's virtual empty obeys min_count. Actual observed cells obey count threshold. strict explicitly masks sum when count < min_count, including the virtual zero artifact. It does not fill actual nulls.
- Cells have size (all included rows), count (non-null values), final sum, native_sum, member row IDs and kind. Absent has no aggregate. A scaffold-empty cell has size=0. An observed-all-null cell has size>0,count=0. Actual zero from non-null values remains observed-values. Native sum is evidence, not a required policy field if final sum is equal.
- restore_groups: list of exact dimensional keys and mode display (present/size/count/final sum) or binding (also kind and exact ordered row IDs). A display-only restored value with different binding is explicitly flagged. free_groups allow change; every other key in the universe protects candidate binding, including absent cells. The universe is full product of union old/candidate/allowed category labels plus null in each dimension.
- restore_rows preserves old route (effective key, raw-null/outside-domain/category origin per dimension and inclusion). free_rows allows change; others protect candidate route. Group and row policy are independent, so a category addition can be refused even if its group metrics are restored but a protected row's binding shifts. At least one group or row restore target required.
- allowed_settings declares authorized new values for a subset of observed/dropna/min_count/sum_policy; current is always allowed. allowed_additions maps dimension to labels not already in candidate; subsets may be appended in supplied order. No deleting or rearranging existing candidate categories, changing raw rows, creating a new key value or changing grouping dimensionality.
- Bounds: 1..4 scenarios, max 96 rows per scenario/192 total, ≤8 categories per dimension including additions; ≤8 authorized additions total; universe ≤512 keys, settings grid ≤8192, input ≤1 MB. Group policy overlap/unknown targets, invalid types, duplicate JSON keys/row IDs/categories and nonfinite JSON are rejected.

## Optimization and report

For every allowed subset of category additions and every authorized setting combination independently compare all scenarios. Cost is number of additions plus changed settings, then fewer additions, then the ordered addition tuple and setting-value tuple. The first feasible in this cost order is optimal over the finite allowed family. If no feasible plan, choose the fewest violations then the same cost for diagnosis. No claims about performance or general category optimization.

Receipt gives old/candidate/reviewed group table and per-row effective routes, raw native and final sums, inclusion counts, outside-domain row IDs, changes and exact violations. It omits unchanged absent cells from the table but still compares every cell in the declared universe. Group keys are JSON arrays, so null and empty string remain distinct. The proposal is a configuration with tied contract hash, not modified data. Receipts include exact row IDs and group values; keep them as private as underlying data. All examples are synthetic.

## Reproduce tests

    python -B tests/oracle.py
    python -B tests/oracle.py --pure
    python -B tests/guards.py
    python -B tests/fixtures.py

Move examples aside in a fresh extraction before rebuilding them. Actual tests require preinstalled pandas 2.2.3, NumPy; pure planner/oracle and guards need neither. The independent oracle uses integer category codes and per-cell row scans, and separately enumerates all authorized settings. Actual native consumer rebuilds Categorical arrays from raw rows, reads groupby metrics and observed-group member IDs, and checks actual codes/routes. Covered cases include virtual sums, actual zero cancellation, missing/unknown labels, multi-scenario constraints, observed vs unobserved, empty domain/input, min_count and strict mask, group plus row protection, and an eight-addition search. Exact native version is pinned; pure system-Python verification is included but system Python has no pandas installed.

## Limits

No arbitrary pandas aggregation, mixed grouper types, sort/index ordering, pivot_table/crosstab, joins, floating-point values, huge cubes, arbitrary dtype/NaN sentinel conversion, category inference or mutation of a real DataFrame. Pandas categorical grouping behavior and defaults can change across versions; this model is explicitly the tested 2.2.3 profile, not pandas 3.x. A valid mathematical sum does not prove source data completeness, financial interpretation, performance or publication readiness. No real business data or output was tested.
