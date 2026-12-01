---
name: mmcif-conventions
description: |
  How PDB depositions identify chains, residues, entities and ligands in PDBx/mmCIF, and
  which gemmi functions already do that bookkeeping. Use when reading or writing mmCIF
  categories such as entity, struct_asym, entity_poly_seq, pdbx_poly_seq_scheme or
  pdbx_nonpoly_scheme; when code mixes author ids (auth_*) and label ids (label_*); when
  renumbering residues, mapping a model back to a deposited entry, or assigning entity or
  chain ids to ligands and waters; or when a written CIF fails to round-trip.
---

# mmCIF conventions for PDB depositions

A PDB entry names every atom twice. Getting the two id sets confused, or inventing ids that
break the links between categories, produces files that parse but cannot be compared with the
entry they came from.

Each statement below is marked with where it comes from:

- **[gemmi]** stated in the gemmi documentation (`mol.html`, `cif.html`).
- **[dict]** from the wwPDB PDBx/mmCIF dictionary, written from memory. Check the dictionary
  page for the item (`https://mmcif.wwpdb.org/dictionaries/mmcif_pdbx_v50.dic/Items/_<category>.<item>.html`)
  before relying on it for anything that matters.

## Two id sets

| | Author ids | Label ids |
| --- | --- | --- |
| Chain | `auth_asym_id` | `label_asym_id` |
| Residue number | `auth_seq_id` + `pdbx_PDB_ins_code` | `label_seq_id` |
| Assigned by | the depositor | the PDB |
| Used in | papers, PDB-format files, viewers | links between mmCIF categories |

- One author chain is split into several label chains. gemmi calls a label chain a
  *subchain*. **[gemmi]**
- `label_seq_id` is a positive integer with no insertion codes; the insertion code lives only
  in `pdbx_PDB_ins_code`. **[gemmi]** It is the residue's 1-based position in
  `entity_poly_seq` (`num`), so it counts unobserved residues too. **[dict]**
- Waters and ligands have a null `label_seq_id` (`.`), so label ids alone do not tell two
  waters of one label chain apart. **[gemmi]**
- Author numbers can be negative, skip, repeat with insertion codes, and run in any order.
  Never sort residues by `(number, insertion code)`; keep file order. **[dict]**
- A reader keeps one id set. gemmi stores the author name when present, otherwise the label
  name, and keeps `Residue.subchain` and `Residue.label_seq` beside it. **[gemmi]** biotite's
  `get_structure(use_author_fields=...)` picks one; ask for the other with `extra_fields`.
  Find out which set a structure carries before looking anything up.

## Entities

- An entity is a chemically distinct part: a polymer, ligand, ion or water. Ligands with the
  same residue name are the same entity; polymers with the same sequence are the same
  entity. **[gemmi]**
- So a second copy of a ligand reuses the existing entity id and only gets a new label
  chain. A new entity is needed only for a component the entry does not have.
- Entities are linked to label chains, not author chains (`struct_asym.entity_id`).
  **[gemmi]**
- In PDB entries the polymer of an author chain is one label chain, every other residue is
  its own label chain, and the waters of an author chain share one. The specification does
  not guarantee this. **[gemmi]**
- Entity types are `polymer`, `non-polymer`, `water` and `branched`. **[dict]** The gemmi
  page still says the wwPDB treats sugars as non-polymers; since the 2020 carbohydrate
  remediation, glycans are `branched` entities listed in `pdbx_branch_scheme`, not in
  `pdbx_nonpoly_scheme`. **[dict]** Check a recent entry with a glycan before writing code
  for them.

## Categories and what links them

All **[dict]**; check keys against the dictionary.

| Category | One row per | Key columns |
| --- | --- | --- |
| `entity` | entity | `id`; `type` |
| `entity_poly` | polymer entity | `entity_id`; `pdbx_strand_id` lists author chains |
| `entity_poly_seq` | sequence position and monomer | `entity_id`, `num`, `mon_id` |
| `struct_asym` | label chain | `id` (= `label_asym_id`); `entity_id` |
| `pdbx_poly_seq_scheme` | polymer residue, observed or not | `asym_id`, `entity_id`, `seq_id`, `mon_id` |
| `pdbx_nonpoly_scheme` | ligand or water | `asym_id`, `ndb_seq_num` |
| `pdbx_entity_nonpoly` | non-polymer entity | `entity_id`; `comp_id` |
| `chem_comp` | component used | `id` |

- Every polymer `atom_site` row must match an `entity_poly_seq` row on
  `(label_entity_id, label_seq_id, label_comp_id)`.
- `pdbx_poly_seq_scheme` is the table that maps label ids to author ids:
  `asym_id`/`seq_id` are the label ids, `pdb_strand_id`/`pdb_seq_num`/`pdb_ins_code` the
  author ids. `pdb_seq_num` is filled for every row; `auth_seq_num` and `auth_mon_id` are
  `?` where the residue is not observed.
- The scheme tables are keyed on label ids. Nothing makes the author ids in them unique, so
  a lookup by author ids must handle two rows with the same key.
- **Microheterogeneity** (two residue names at one sequence position, e.g. CYS/CSO) is
  written as two `entity_poly_seq` rows with the same `num` and `hetero = y`, and two scheme
  rows. gemmi writes it in `Entity.full_sequence` as comma-separated names (`'N2C,NCY'`);
  `Entity.first_mon(item)` takes the first. **[gemmi]**

## `?` and `.`

- `?` means unknown and `.` means not applicable. PDB software writes `.` for mandatory
  items and `?` for optional ones, which departs from CIF 1.1. **[gemmi]**
- Compare after mapping both to one value. In gemmi: `cif.is_null()`, `cif.as_string()`,
  `cif.as_int()`, `cif.as_number()` (NaN for nulls); `block.get_mmcif_category(cat)` turns
  `?` into `None` and `.` into `False` unless `raw=True`. **[gemmi]**

## Use gemmi before writing this yourself

All **[gemmi]**. Read the linked section before use; signatures change between versions.

- `st.setup_entities()` after reading a file. It runs, in order, `add_entity_types()`,
  `assign_subchains()`, `ensure_entities()` and `deduplicate_entities()`.
- `st.assign_label_seq_id()` aligns the model to the full sequence (SEQRES) and sets
  `Residue.label_seq`. It does nothing if `label_seq` is set or the sequence is unknown.
- `gemmi.align_sequence_to_polymer(full_sequence, polymer, polymer_type, scoring)` aligns a
  sequence to the residues of a chain.
- `st.assign_best_sequences(seqs)` picks the best-matching sequence for each chain.
- Tables: `block.find('_entity_poly_seq.', ['entity_id', 'num', 'mon_id'])` (empty if a tag
  is absent), `block.find_mmcif_category(cat)`, `block.get_mmcif_category(cat)`,
  `block.set_mmcif_category(name, dict)`.
- Writing: `st.make_mmcif_document()`, `st.make_mmcif_block(groups)`,
  `st.update_mmcif_block(block)`, `st.make_mmcif_headers()`; choose categories with
  `gemmi.MmcifOutputGroups`.

Docs: <https://gemmi.readthedocs.io/en/latest/mol.html> (sections "PDBx/mmCIF format",
"Entity", "Sequence") and <https://gemmi.readthedocs.io/en/latest/cif.html>.

## Checks before writing a CIF with deposited ids

1. Every `label_entity_id` in `atom_site` has an `entity` row, and no two entities describe
   the same component or the same polymer sequence.
2. Every `label_asym_id` has a `struct_asym` row pointing at that entity.
3. Polymer rows match `entity_poly_seq`; ligand and water rows have `label_seq_id` `.`.
4. Author ids come from the scheme table of the entry, not from the model's own numbering.
5. Read the written file back by author ids and by label ids and compare with the entry.
