# GCF_000001405.40_GRCh38.p14_genomic_2024_08.twist_cgp_mane.exons_500bp_v1.0.1.bed

Code to build and test the Twist CGP 500 bp BED v1.0.1, and the results of the DNAnexus job that ran it.

- Jira: [DI-4390](https://cuhbioinformatics.atlassian.net/browse/DI-4390) (epic DI-3197, Atlas solid cancer pipeline)
- Confluence: [controlled file page](https://cuhbioinformatics.atlassian.net/wiki/spaces/DV/pages/4888887298)
- Previous version: `GCF_000001405.40_GRCh38.p14_genomic_2024_08.twist_cgp_mane.exons_500bp_v1.0.0.bed` (DI-4357)

## What the file is

The coding exons of the 5 bp panel BED v1.0.0 padded to ±500 bp (`bedtools slop -b 495`, one row per exon, not
merged), as in v1.0.0, with the two TERT promoter hotspots added. 4 columns: chromosome, start (0-based), end,
transcript. GRCh38, no `chr` prefix. Used as `panel_bed` for eggd_vep in Atlas: variants outside these regions are
removed before annotation, and output is restricted to the transcripts in column 4.

## What's new in v1.0.1

Two 3 bp rows for the TERT promoter hotspots, on TERT's MANE Select transcript, with no flanking bases (the padding is not applied to them):

| Row | Hotspot | GRCh37 (1-based) | GRCh38 (1-based) |
|---|---|---|---|
| `5  1295111  1295114  NM_198253.3` | C228T, chr5:1295113 | chr5:1295227-1295229 | chr5:1295112-1295114 |
| `5  1295133  1295136  NM_198253.3` | C250T, chr5:1295135 | chr5:1295249-1295251 | chr5:1295134-1295136 |

These are the windows used in the earlier GRCh38 BEDs (v1.1.0 of the `GCF_..._250806` exons and Atlas panel
BEDs), which lifted the GRCh37 SOL-91 hotspot rescue sites to GRCh38 (−115 bp at this locus). Every other row
is unchanged from v1.0.0.

Both hotspots already lie inside the padded region of TERT exon 1 in v1.0.0 (`5  1294270  1295489  NM_198253.3`),
so adding them does not change which variants pass the eggd_vep panel filter; the rows record the hotspots
explicitly, as in the 5 bp BEDs.

## Files

| File | Purpose |
|---|---|
| `tert_hotspots.tsv` | The two hotspot rows (chrom, start, end, symbol, transcript, exon label); the single source for all v1.0.1 BEDs |
| `build.sh` | Appends the hotspot rows to v1.0.0 in its layout and sorts as v1.0.0 (chromosome, start, end) |
| `test.sh` | The tests, one numbered PASS/FAIL line each; `--selftest` proves `build.sh` and the tests on a fixture, including negative controls |
| `run_sak.sh` | Uploads the scripts and runs self-test, build and tests in one app-swiss-army-knife job |
| `results/` | Outputs of that job: the BED, `*.selftest.txt`, `*.tests.txt`, `*.sha256` |

`build.sh`, `test.sh` and `tert_hotspots.tsv` are identical in the repos for the 5 bp panel and symbols v1.0.1 BEDs.

The eggd_vep end-to-end test with this file as `panel_bed` is in the CGP_5BP repo
(`GCF_000001405.40_GRCh38.p14_genomic_2024_08.twist_cgp_mane.cgp_5bp_v1.0.0.bed.gz`, `e2e/`).

## Reproduce

```bash
bash run_sak.sh      # logged in to DNAnexus with access to the input projects
```

Inputs (DNAnexus):

| Input | File ID |
|---|---|
| `..._exons_5bp_v1.0.0.bed` | `project-JG3GG884YjyzxQFFf00YB8by:file-JG4ffK040vjK6ZY6fFbb3FF5` |
| GRCh38 GIABv3 noChr `.fasta.gz`, `.fai`, `.gzi` | `project-Fkb6Gkj433GVVvj73J7x8KbV:file-Gb757784XGyY3FPvkPQ74K9z`, `file-Gb7578Q4XGyQ8xfvyxJkBgx7`, `file-Gb757984XGyQvyqQy20b6fP2` |
| `MANE.GRCh38.v1.4.refseq_genomic.gff.gz` | `project-JG3F1J04J0j73kfZP6B9GpGZ:file-JG3Q5j84B4X661v3Kg34ppK1` |
| `twist_Oncology_DNA_CGP_Panel_Bed_Files.zip` | `project-JG3GG884YjyzxQFFf00YB8by:file-JG441p84Yjyy26qGZ0KbzjV6` |

## Results

Build and test: app-swiss-army-knife 5.2.1 job `job-JG5K6984YjyzxQFFf00Z00zQ` (bedtools v2.31.1, samtools 1.21),
in `project-JG3GG884YjyzxQFFf00YB8by:/exons_500bp_v1.0.1/`.

- Self-test: `SELF-TEST OK` (`results/*.selftest.txt`)
- Tests: 11 passed, 0 failed (`results/*.tests.txt`)
- Output: `project-JG3GG884YjyzxQFFf00YB8by:file-JG5K99Q4G7bzz2P7v2BFy8qZ`, 8,486 rows, 576 transcripts
- SHA-256: `5d9a5c4d1cb672eee9b4237145e62952bee9b64da4877135e5ac6cdf5384765f`
- eggd_vep end-to-end test with this file as `panel_bed` (CGP_5BP repo, `e2e/`): jobs `job-JG5KX404YjyQ7Yx6B2PyPY04`
  (synthetic VCF) and `job-JG5KX4Q4YjyQ8qkvPb2J1fF3` (26005Q0047); every reported variant lies in this file, and both
  TERT hotspots are kept
