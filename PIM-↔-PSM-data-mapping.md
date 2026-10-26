# PIM ↔ PSM data mapping

> Scope: how `SysML2.NET` maps the Systems Modeling API & Services **Platform Independent Model**
> (Clause 7) onto its **REST/HTTP Platform Specific Model** (Clause 8), and the specification
> grounds for every point where the two disagree.

## 1. Why there are two models

*One paragraph: the PIM is the platform-independent API model; the PSM is its HTTP binding.
Clause 8.1.2 Table 9 relates them. Neither is a redundant copy of the other.*

| | PIM | PSM |
|---|---|---|
| Location | `SysML2.NET/PIM/` | `SysML2.NET/PSM/` |
| Source of truth | OMG `ptc/25-02-29`, `Systems-Modeling-API.xmi` + Clause 7 prose | `Resources/ptc-25-02-30.json` (OpenAPI) |
| Authored how | hand-written | generated into `PSM/AutoGenDto/` |
| Shape | `Guid` references, `[Property]` decorators | `@id` / `@type`, nullable members, request/response families |

**Source ranking (Clause 2):** where the specification document and the machine-readable files
conflict, the machine-readable files win.

## 2. The mapping contract

*Describe the three interfaces and the one helper. Keep it to the signatures.*

- `IPimMappable<TRecord>` — `SysML2.NET/PSM/DTO/IPimMappable.cs`
  - `TRecord ToPim()` and `void FromPim(TRecord record)`
  - `FromPim` is an **instance mutator**, not a static factory, because static abstract interface
    members are unavailable on `netstandard2.1`
- `IRequest<TRecord>` — `SysML2.NET/PSM/DTO/IRequestOfTRecord.cs`
- `IResponse<TRecord>` — `SysML2.NET/PSM/DTO/IResponseOfTRecord.cs`
- `PimMapper` — `SysML2.NET/PSM/DTO/PimMapper.cs`
  - `Map<TPsm, TRecord>(record)` → `null` in, `null` out
  - `MapAll<TPsm, TRecord>(records)` → throws `ArgumentNullException`, preserves source order

A PSM type whose payload the PIM cannot carry implements the **non-generic** `IRequest` /
`IResponse` only. *(Today that is `Error` alone.)*

## 3. Type correspondence

| PIM type (`SysML2.NET/PIM/DTO/`) | PSM response | PSM request | Mechanism |
|---|---|---|---|
| `Branch` | `Branch` | `BranchRequest` | partial |
| `Commit` | `Commit` | — | partial |
| `CommitReference` | *abstract* | *abstract* | realized by `Branch` / `Tag` |
| `CompositeConstraint` | `CompositeConstraint` | `CompositeConstraintRequest` | partial |
| `Constraint` | *abstract* | *abstract* | `ConstraintMapper` |
| `DataDifference` | `DataDifference` | — | partial |
| `DataIdentity` | `DataIdentity` | `DataIdentityRequest` | partial |
| `DataVersion` | `DataVersion` | — | partial |
| `ExternalData` | `ExternalData` | `ExternalDataRequest` | partial |
| `ExternalRelationship` | `ExternalRelationship` | `ExternalRelationshipRequest` | partial |
| `MergeResult` | `MergeOutcome` | — | `MergeResultMapper` |
| `PrimitiveConstraint` | `PrimitiveConstraint` | `PrimitiveConstraintRequest` | partial |
| `Project` | `Project` | `ProjectRequest` | partial |
| `ProjectUsage` | `ProjectUsage` | `ProjectUsageRequest` | partial |
| `Query` | `Query` | `QueryRequest` | partial |
| `Tag` | `Tag` | `TagRequest` | partial |

**Totals:** 13 response partials + 10 request partials in `SysML2.NET/PSM/DTO/Mapping/`,
2 dedicated mappers, 2 abstract bases.

## 4. How a mapping is written

*Explain the convention: one `*.Mapping.cs` partial per PSM type, never touching
`PSM/AutoGenDto/`, so regeneration cannot clobber a mapping.*

```csharp
public partial class Branch : IResponse<PIM.DTO.Branch>
{
    public PIM.DTO.Branch ToPim() => new PIM.DTO.Branch { /* … */ };

    public void FromPim(PIM.DTO.Branch record) { /* … */ }
}
```

House rules to state explicitly:
- the partial carries the interface declaration; the generated half carries the members
- every `FromPim` guards `record == null` with `ArgumentNullException`
- collections are copied, never aliased (`[.. this.Alias ?? []]`)

## 5. Mapping the query condition tree

*`ConstraintMapper` — `SysML2.NET/PSM/DTO/ConstraintMapper.cs`.*

`IConstraint` and `IConstraintRequest` carry no PIM counterpart of their own, so alternative
dispatch lives in the mapper rather than on the types. Document the six directions
(`ToPim` ×2, `ToResponse`, `ToRequest`, plus the operator literal maps) and note that an
alternative the other side does not model raises `NotSupportedException`.

**Trap worth calling out:** `CompositeConstraintRequest`'s composed conditions are typed by the
*response* family `IConstraint`, not `IConstraintRequest`, so the recursion crosses families.

## 6. Mapping an either/or record

*`MergeResultMapper` + `MergeOutcome` — the PIM `MergeResult` holds either a merge commit or the
conflicting data identities.*

Clause 7.2.3 requires exactly one alternative, so the PSM side models it as a closed union
(`MergeOutcome.Merged(...)` / `MergeOutcome.Conflicted(...)`, with `Match`, `TryGetMergeCommit`,
`TryGetConflict`) rather than two nullable members. A record holding neither raises
`IncompleteModelException`; a record holding conflicts reads as unsuccessful even when it also
names a commit.

## 7. Divergence ledger

The substance of the page. Every row is a point where PIM and PSM genuinely disagree, with the
clause that settles it.

| Type | Divergence | Resolution | Ground |
|---|---|---|---|
| `Branch` | `head` and `referencedCommit` are two PSM members | one PIM member supplies both | Clause 7.1.2 — `head` redefines `referencedCommit` |
| `BranchRequest` | no `referencedCommit` on the request | `head` only | Clause 7.1.2 |
| `Tag` | `taggedCommit` and `referencedCommit` | one PIM member supplies both | Clause 7.1.2 — `taggedCommit` redefines `referencedCommit` |
| `Commit` | PSM response models no `change` / `versionedData` | `change` rides the request; versioned data has its own endpoint | *cite* |
| `DataVersion` | PSM models no `commit` member | mandatory PIM `DataVersion::commit` and derived `project` come from the route | *cite* |
| `DataDifference` | PSM carries whole data versions, PIM carries identifiers | reconstructed version holds its identifier alone | *cite* |
| `Project` | PSM models no project member for `commits`, `queries`, `commitReferences`, `branches`, `tags` | not carried; reached through their own endpoints | *cite* |
| `Query` | PSM names the owner `owningProject`, PIM names it `project`; no `scope` / `orderBy` | renamed on the wire; the two are not carried | *cite* |
| `QueryRequest` | no `project`, `scope` or `orderBy` | not carried | *cite* |

### 7.1 Nullability divergences

The OpenAPI declares several members nullable that `ptc/25-02-29` fixes at `[1..1]`.
*Record each, and state that a PSM divergence from the PIM is a question for the specification,
not a defect in our PIM types.*

| Member | PIM (`ptc/25-02-29`) | OpenAPI | How the mapper bridges it |
|---|---|---|---|
| `Branch.head` | `[1..1]` | nullable | `this.Head ?? this.ReferencedCommit` |
| `Query.where` | `[1..1]` | nullable | *fill in* |
| `Record.description` | `[1..1]` | nullable | *fill in* |
| `CommitReference.deleted` | `[1..1]` | nullable | `?? default` |
| `MergeResult.mergeCommit` | `[0..1]` → `Guid?` | nullable | `null` is absence; no `Guid.Empty` sentinel |

**Convention to state once:** request-side optional members collapse to `?? Guid.Empty` when the
PIM member is non-nullable; `[0..1]` PIM members are modelled as `Guid?` and tested against
`null`.

### 7.2 Known open questions

*Anything where the specification is ambiguous and we picked a reading. One line each, with the
clause, noting the clause admits more than one reading.*

## 8. Verification

Covered by three fixtures under `SysML2.NET.Tests/PSM/DTO/`:

- `PimMappingTestFixture` — a `Verify{Type}RoundTrip` test per mapped type, plus
  `VerifyContractCoverage`, which asserts every PSM type that should declare a PIM counterpart
  does
- `MergeResultMapperTestFixture` — `VerifyToPsm`, `VerifyToPim`, `VerifyRoundTrip`
- `MergeOutcomeTestFixture` — `VerifyMerged`, `VerifyConflicted`, `VerifyMatch`

*State plainly what this measures: round-trip fidelity for the members both models carry. It is
not a conformance claim.*

## 9. References

- OMG Systems Modeling API & Services 1.0 — Clause 7 (PIM), Clause 8 (PSM), Clause 8.1.2 Table 9
- `ptc/25-02-29` `Systems-Modeling-API.xmi` — **not in the repository**; fetch from
  `https://www.omg.org/spec/SystemsModelingAPI/20250201/Systems-Modeling-API.xmi`
- `Resources/ptc-25-02-30.json` — the normative OpenAPI document
