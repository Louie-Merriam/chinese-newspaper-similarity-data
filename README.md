# Chinese Newspaper Similarity Data

This repository packages the data tables and figures used in a study of similarity across Chinese newspapers using both text-based and vision-based cosine similarity measures.

## Repository Layout

- `data/csv/`
  - `Newspaper_pairs_by_average_similarity__Text___Vision_.csv`: average pairwise cosine similarity for all newspaper pairs, with `vision` and `text` columns.
  - `vision_text_pairs.csv`: side-by-side ranked pairs for the vision and text measures.
  - `Ranked_by_Text_average__desc_.csv`: pairwise averages sorted by text similarity.
  - `Ranked_by_Vision_average__desc_.csv`: pairwise averages sorted by vision similarity.
  - `Newspaper_Pairs_by_Average_Cosine_Similarity.csv`: average cosine similarity by newspaper pair.
  - `Archive_Similarity_Table.csv`: archive similarity matrix for the 1938 archive set.
- `data/workbooks/`
  - Original Excel workbooks copied as-is from the local analysis files, including the `FINAL` and `UPDATED_NO_ARCHIVE` variants.
  - `EastView_LQRCN-OA1_title-list.xlsx`: title list workbook associated with the newspaper corpus.
- `figures/pairwise/`
  - 21 pairwise PNG plots, one for each newspaper pair.
- `figures/summary/`
  - Summary plots exported during analysis.
- `figures/newspaper_pair_plots.zip`
  - Zip archive copy of the pairwise plot set.

## Notes

- Original filenames have been preserved.
- Files were copied from the author's local analysis directory into this repository without changing their contents.
- Multiple workbook versions are included verbatim because their filenames indicate different analysis states.
- No license file has been added yet. Public availability on GitHub does not by itself grant reuse permissions.

## Included Newspaper Titles

- `beijingribao`
- `hunan-guomin-ribao`
- `jiangshengbao`
- `shangwu-ribao`
- `shenbao`
- `xinxinxinwen`
- `yuehuabao`
