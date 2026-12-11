# Immediate Actions - High-Value Files

Based on AST analysis, here are the concrete next steps.

## Summary

- **Files Present:** 22/26 (84.6%)
- **Function parity:** 614/880 matched (target 962) — 69.8%
- **Class/type parity:** 68/90 matched (target 97) — 75.6%
- **Combined symbol parity:** 682/970 matched (target 1059) — 70.3%
- **Average inline-code cosine:** 0.10 (function body across 22 matched files)
- **Average documentation cosine:** 0.41 (doc text across 22 matched files)
- **Cheat-zeroed Files:** 1
- **Critical Issues:** 22 files with <0.60 function similarity
- **Needs Review:** 0 files with 0.60-0.84 function similarity
- **Excellent:** 0 files with >=0.85 function similarity

## Priority 1: Fix Incomplete High-Dependency Files

No incomplete high-dependency files detected.

## Priority 2: Port Missing High-Value Files

Critical missing files (>10 dependencies):

No missing high-value files detected.

## Detailed Work Items

Every matched file is listed below with function and type symbol parity.

### 1. map.slice

- **Target:** `map.Slice`
- **Similarity:** 0.04
- **Dependents:** 5
- **Priority Score:** 5207609.5
- **Functions:** 52/72 matched (target 78)
- **Missing functions:** `into_iter`, `into_iter`, `default`, `default`, `eq`, `eq`, `eq`, `eq`, `slice_index`, `check`, `slice_index_mut`, `check_mut`, `slice_new`, `slice_new_mut`, `slice_get_index_mut`, `slice_split_first`, `slice_split_first_mut`, `slice_split_last`, `slice_split_last_mut`, `slice_get_range`
- **Types:** 4/4 matched (target 8)
- **Missing types:** _none_
- **Tests:** 0/12 matched

### 2. rayon.set

- **Target:** `rayon.Set`
- **Similarity:** 0.00
- **Dependents:** 0
- **Priority Score:** 535610.0
- **Functions:** 3/46 matched (target 7)
- **Missing functions:** `into_par_iter`, `fmt`, `into_par_iter`, `into_par_iter`, `clone`, `fmt`, `par_drain`, `par_difference`, `par_symmetric_difference`, `par_intersection`, `par_union`, `par_eq`, `par_is_disjoint`, `par_is_superset`, `par_is_subset`, `clone`, `fmt`, `drive_unindexed`, `clone`, `fmt`, `drive_unindexed`, `clone`, `fmt`, `drive_unindexed`, `clone`, `fmt`, `drive_unindexed`, `par_sorted_by`, `par_sort_by_key`, `par_sort_unstable`, `par_sort_unstable_by`, `par_sorted_unstable_by`, `par_sort_unstable_by_key`, `par_sort_by_cached_key`, `from_par_iter`, `par_extend`, `par_extend`, `insert_order`, `partial_eq_and_eq`, `extend`, `comparisons`, `iter_comparisons`, `check`
- **Types:** 0/10 matched (target 2)
- **Missing types:** `Bucket`, `Item`, `Iter`, `IntoParIter`, `ParIter`, `ParDrain`, `ParDifference`, `ParIntersection`, `ParSymmetricDifference`, `ParUnion`
- **Tests:** 0/6 matched

### 3. rayon.map

- **Target:** `rayon.Map`
- **Similarity:** 0.01
- **Dependents:** 0
- **Priority Score:** 415009.9
- **Functions:** 5/41 matched (target 11)
- **Missing functions:** `into_par_iter`, `fmt`, `into_par_iter`, `into_par_iter`, `clone`, `fmt`, `into_par_iter`, `into_par_iter`, `fmt`, `par_drain`, `par_keys`, `par_values`, `par_eq`, `clone`, `fmt`, `clone`, `fmt`, `par_values_mut`, `par_values_mut`, `par_sorted_by`, `par_sort_by_key`, `par_sort_unstable_keys`, `par_sort_unstable_by`, `par_sorted_unstable_by`, `par_sort_unstable_by_key`, `par_sort_by_cached_key`, `fmt`, `from_par_iter`, `par_extend`, `par_extend`, `insert_order`, `partial_eq_and_eq`, `extend`, `keys`, `values`, `values_mut`
- **Types:** 4/9 matched (target 4)
- **Missing types:** `Item`, `Iter`, `ParIterMut`, `ParDrain`, `ParValuesMut`
- **Tests:** 0/6 matched

### 4. set.iter

- **Target:** `set.Iter`
- **Similarity:** 0.04
- **Dependents:** 0
- **Priority Score:** 96809.6
- **Functions:** 48/57 matched (target 73)
- **Missing functions:** `new`, `new`, `new`, `new`, `new`, `new`, `new`, `size_hint`, `fmt`
- **Types:** 11/11 matched
- **Missing types:** _none_

### 5. set.slice

- **Target:** `set.Slice`
- **Similarity:** 0.05
- **Dependents:** 0
- **Priority Score:** 84509.5
- **Functions:** 33/41 matched (target 52)
- **Missing functions:** `into_iter`, `default`, `eq`, `eq`, `eq`, `eq`, `slice_index`, `check`
- **Types:** 4/4 matched
- **Missing types:** _none_
- **Tests:** 0/2 matched

### 6. arbitrary

- **Target:** `Arbitrary`
- **Similarity:** 0.00
- **Dependents:** 0
- **Priority Score:** 60810.0
- **Functions:** 2/8 matched (target 2)
- **Missing functions:** `arbitrary`, `arbitrary_take_rest`, `arbitrary`, `arbitrary_take_rest`, `arbitrary`, `arbitrary`
- **Types:** 0/0 matched (target 4)
- **Missing types:** _none_

### 7. map

- **Target:** `Map`
- **Similarity:** 0.08
- **Dependents:** 0
- **Priority Score:** 51409.2
- **Functions:** 108/112 matched (target 141)
- **Missing functions:** `fmt`, `index`, `index_mut`, `extend`
- **Types:** 2/2 matched
- **Missing types:** _none_

### 8. borsh

- **Target:** `Borsh`
- **Similarity:** 0.02
- **Dependents:** 0
- **Priority Score:** 40709.8
- **Functions:** 3/7 matched
- **Missing functions:** `serialize`, `serialize`, `map_borsh_roundtrip`, `set_borsh_roundtrip`
- **Types:** 0/0 matched (target 4)
- **Missing types:** _none_
- **Tests:** 0/2 matched

### 9. map.iter

- **Target:** `map.Iter`
- **Similarity:** 0.05
- **Dependents:** 0
- **Priority Score:** 38109.5
- **Functions:** 64/67 matched (target 155)
- **Missing functions:** `new`, `new`, `new`
- **Types:** 14/14 matched
- **Missing types:** _none_

### 10. map.mutable

- **Target:** `map.Mutable`
- **Similarity:** 0.06
- **Dependents:** 0
- **Priority Score:** 31309.4
- **Functions:** 5/8 matched (target 5)
- **Missing functions:** `key_mut`, `key_mut`, `key_mut`
- **Types:** 5/5 matched
- **Missing types:** _none_

### 11. set

- **Target:** `Set`
- **Similarity:** 0.19
- **Dependents:** 0
- **Priority Score:** 30208.1
- **Functions:** 97/99 matched (target 133)
- **Missing functions:** `fmt`, `extend`
- **Types:** 3/3 matched
- **Missing types:** _none_

### 12. inner

- **Target:** `inner.Inner`
- **Similarity:** 0.18
- **Dependents:** 0
- **Priority Score:** 25808.2
- **Functions:** 53/55 matched (target 66)
- **Missing functions:** `par_drain`, `assert_send_sync`
- **Types:** 3/3 matched
- **Missing types:** _none_
- **Tests:** 0/1 matched

### 13. serde

- **Target:** `Serde`
- **Similarity:** 0.21
- **Dependents:** 0
- **Priority Score:** 21507.9
- **Functions:** 11/11 matched (target 36)
- **Missing functions:** _none_
- **Types:** 2/4 matched (target 3)
- **Missing types:** `Value`, `Deserializer`

### 14. map.raw_entry_v1

- **Target:** `map.RawEntryV1`
- **Similarity:** 0.14
- **Dependents:** 0
- **Priority Score:** 15308.6
- **Functions:** 45/46 matched (target 56)
- **Missing functions:** `assert_send_sync`
- **Types:** 7/7 matched (target 9)
- **Missing types:** _none_
- **Tests:** 0/1 matched

### 15. map.entry

- **Target:** `map.Entry`
- **Similarity:** 0.16
- **Dependents:** 0
- **Priority Score:** 13508.4
- **Functions:** 32/33 matched (target 73)
- **Missing functions:** `assert_send_sync`
- **Types:** 2/2 matched (target 6)
- **Missing types:** _none_
- **Tests:** 0/1 matched

### 16. map.serde_seq

- **Target:** `map.SerdeSeq`
- **Similarity:** 0.16
- **Dependents:** 0
- **Priority Score:** 10808.4
- **Functions:** 6/6 matched (target 12)
- **Missing functions:** _none_
- **Types:** 1/2 matched
- **Missing types:** `Value`

### 17. inner.entry

- **Target:** `inner.Entry`
- **Similarity:** 0.17
- **Dependents:** 0
- **Priority Score:** 3608.3
- **Functions:** 34/34 matched
- **Missing functions:** _none_
- **Types:** 2/2 matched
- **Missing types:** _none_

### 18. set.mutable

- **Target:** `set.Mutable`
- **Similarity:** 0.17
- **Dependents:** 0
- **Priority Score:** 608.3
- **Functions:** 3/3 matched
- **Missing functions:** _none_
- **Types:** 3/3 matched
- **Missing types:** _none_

### 19. inner.extract

- **Target:** `inner.Extract`
- **Similarity:** 0.08
- **Dependents:** 0
- **Priority Score:** 509.2
- **Functions:** 4/4 matched
- **Missing functions:** _none_
- **Types:** 1/1 matched
- **Missing types:** _none_

### 20. util

- **Target:** `Util`
- **Similarity:** 0.37
- **Dependents:** 0
- **Priority Score:** 406.3
- **Functions:** 4/4 matched
- **Missing functions:** _none_
- **Types:** 0/0 matched (target 6)
- **Missing types:** _none_

### 21. sval

- **Target:** `Sval`
- **Similarity:** 0.07
- **Dependents:** 0
- **Priority Score:** 209.3
- **Functions:** 2/2 matched (target 4)
- **Missing functions:** _none_
- **Types:** 0/0 matched (target 1)
- **Missing types:** _none_

### 22. macros

- **Target:** `Macros [ZERO]`
- **Similarity:** 0.00
- **Dependents:** 0
- **Priority Score:** 10.0
- **Functions:** 0/0 matched (target 6)
- **Missing functions:** _none_
- **Types:** 0/0 matched
- **Missing types:** _none_

## Success Criteria

For each file to be considered "complete":
- **Similarity ≥ 0.85** (Excellent threshold)
- All public APIs ported
- All tests ported
- Documentation ported
- port-lint header present

## Reexport / Wiring Modules

These files match `reexport_modules` patterns in `.ast_distance_config.json`. They are filtered out of
normal priority and missing-file ladders because they are wiring
modules, not direct logic ports. Consult them for call-site routing;
do not treat them as the next implementation target by default.

### Missing

| Source | Expected target | Deps | Source path | Expected path |
|--------|-----------------|------|-------------|---------------|
| `lib` | `Lib` | 0 | `lib.rs` | `Lib.kt` |
| `rayon.mod` | `rayon.Mod` | 0 | `rayon/mod.rs` | `rayon/Mod.kt` |

