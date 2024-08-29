# Reproductions in MARC2RDA Mapping and Transformation
* See [Working Google Folder (internal)](https://drive.google.com/drive/folders/1SRoFlZnNAppKATzJB8QrlO5xhYaQrnFn?usp=drive_link)
* See [Summary Google Doc](https://docs.google.com/document/d/1cly9kfJViZOEwc7hoYIhUM2zVkdVudSU_LUWxodcOAw/edit?usp=sharing)
## Minting Entities
- First, evaluate whether Condition 1 or Condition 2 under Conditions for Mapping below, is present in the record.
- If either Condition is present, mint an IRI for the Original Manifestation (OriginalM)
- To relate the OriginalM to the IRI for the manifestation being described (ReproM):
--Check the value for Form of Item in 008 (008/23 for format Books, Computer Files, Continuing Resources, Music, and Mixed Materials; 008/29 Cartographic Materials or Visual Materials, which use 008/29).  
-- If value is "o" (letter o lowercase, online), use property [ReproM] http://rdaregistry.info/Elements/m/P30043 //"is electronic reproduction of manifestation of"// [OriginalM]
-- If value is not "o", use property [ReproM] http://rdaregistry.info/Elements/m/P30043 //"is reproduction of manifestation of"// [OriginalM] 
- Relate the OriginalM to the Expression which has been minted for the ReproM, using property http://rdaregistry.info/Elements/m/P30136 //"Has expression manifested"//
--

## Conditions for Mapping
**Condition 1 (provider-neutral online electronic records):**

- 588 (Source of description note) if a 588 tag is present in which $a contains the text string "version record."

**Condition 2 ((microforms, online electronic access, POD and photocopy):**

- 533 (Reproduction note) if a 533 tag is present for which $a does not contain the text string "also available as."

_**Check for condition one, if not present, check for condition 2.**_

## Transformation Guidelines
# Strategic Planning
* See [Google Doc](https://docs.google.com/document/d/1OX1v6jOzSLXOSpYUhNd_XYBZQK_zIw428V12e_iQfVg/edit?usp=sharing)