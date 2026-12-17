# Importing the microscopy collection

[Open the notebook in Google Colab](https://colab.research.google.com/github/qleapai/2026_ML_for_Microscopy/blob/datasets/catalog/Drive_import.ipynb). Sign in to the intended account, read the cells and choose **Runtime → Run all**. Google will ask for access to your Drive. The destination is **My Drive / Microscopy Hackathon 3 datasets**. No public sharing or e-mail is configured.

## What the queue covers

- **GitHub** stores versioned source ZIPs from the canonical repositories. These snapshots are pinned to the commits listed in the catalogue. Git submodule contents, Git LFS payloads and external hosting links can require separate retrieval. A ZIP is distinct from a fork.
- **Direct sources** include the CC, DD and HH PZT scans, TEM movies, STEM and AFM sources, public Google Drive folders, Zenodo records, selected Hugging Face datasets and the five masked image packages from the organisers’ scoring service. The notebook calls the download endpoint only.
- **Large datasets** can exceed typical Drive quotas. TileBac runs last. Change TILEBAC to False to skip it. The default reserves 2 GB. Check free space before starting. A Colab session can time out during large transfers. Re-run to resume at file boundaries. Do not rely on a partial download as a completed dataset.
- **Manual sources** include the OneDrive and Box folders, NOMAD projects, community collections, restricted data and challenges that need a simulator or instrument. The original brief is the source for access links that can expire. No signed links or credentials are stored in this catalogue.
- **Verification** uses provider checksums when available, and size or ZIP checks for other downloads. The log records files copied by the Drive API separately. Filter the repository table using the **Status** heading. The original links for SPARE and Virtual SEM returned 404. For cards 3.2 and 3.3, all three Python modules in each supplied wheel match [semtwin 0.3.0](https://github.com/daguiam/semtwin-hackathon) byte for byte. Its virtual samples remain on the competition server. SPARE data were unavailable.

## Reading the results

Open transfer.csv in the destination. Review rows marked failed, blocked, quota or manual. Before retrying, check the provider's terms, permissions and free space. No code in the notebook executes downloaded repositories or loads saved Python objects. Treat pickle, model weights and notebooks as untrusted until inspected. The original source licences apply to every collection. A link in the index does not grant redistribution rights.

The microscopy data belong to their original creators. The [organisers’ repository](https://github.com/KalininGroup/2026_ML_for_Microscopy) provides the task descriptions. The [PFM record](https://doi.org/10.5281/zenodo.23320090) is by Roger Proksch, CC BY 4.0. The [1.27 scoring service](https://huggingface.co/spaces/adityaraghavan98/mic-hackathon-1.27-scoring) supplies masked examples. The project catalogue contains no team submissions or voice files.

## Linked repositories

The linked directory contains Git submodules for the accessible challenge repositories that could not be forked during collection. GitHub shows the source and commit for each one. These are links to exact versions, separate from the verified personal forks. To download their contents as well as the challenge tree, run the following commands. Review the downloaded code before executing anything.

```sh
git clone --branch datasets --single-branch https://github.com/qleapai/2026_ML_for_Microscopy.git
cd 2026_ML_for_Microscopy
git submodule update --init --jobs 2
```

The Google Drive notebook downloads separate ZIP files from those same pinned commits.
