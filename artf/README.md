# The ArtF Method: Sustainable Database Construction Techniques

This presentation introduces the sustainable database construction techniques developed through the University of Tsukuba Japanese Art Thesaurus Database (JART-P), initiated in the late 1980s and progressively expanded (1)(2). It also presents the ArtF method, including Semantic Inline Markup (SIM), implemented in the author's 2017 paper, *Comprehensive Research on Genealogy of the Nobukuni Group Swordsmith* (3).

## 1. Main Components of the ArtF Method

### 1.1 Semantic ID (SID) and Semantic Folder (SF)

SID provides meaningful unique identifiers, while SF provides a structure for storing and managing them.

In 1994, JART-P introduced distributed SIDs and was made accessible within the university. In 2005, JART-P was published on the Web using SF and SID and has remained publicly accessible ever since.

### 1.2 Semantic Inline Markup (SIM)

The ArtF method uses eight types of delimiters to identify meaning. Five are based on common or near-common Japanese punctuation conventions (「」（）『』【】《》), and three were assigned to persons and organizations (〔〕), time (〈〉), and place (｛｝). The 2017 paper explicitly defines six of them; 「」 and （） are used in their conventional sense. This approach preserves human readability while clearly communicating semantic boundaries to AI systems.

### 1.3 Multidimensional Thesauri and Educational, Multilingual, General-Purpose VBA

The database developed in the 1990s incorporated more than 20 multidimensional thesauri, addressing limitations of conventional hierarchical thesauri.

For the 2005 Web publication, HTML documents were generated using educational, multilingual, and general-purpose VBA applications.

A particularly important feature is the ability to accommodate changes in HTML standards by modifying variables, without requiring major changes to the underlying programs.

Various types of indexes were also implemented using VBA.

### 1.4 0.html: Instruction Document for AI Systems

In 2026, the author collaborated with AI systems to develop 0.html as an instruction document to help AI systems understand and utilize the structure of SIM.

## 2. Benefits of the ArtF Method

### 2.1 Generation of Multidimensional Thesauri and HTML Documents

The educational, multilingual, general-purpose VBA applications can generate HTML documents from multidimensional thesaurus data. They can also produce multiple types of indexes.

### 2.2 Automatic Glossary Generation Using SIM

Various glossaries can be automatically generated from SIM-annotated texts according to their semantic categories.

### 2.3 Energy Efficiency and Reduction of Characters and AI Tokens

In 2026, ArtF SIM was compared with RDF using the author's 2017 paper. For the genealogy, the reduction in character count was about 82–94%, depending on how the RDF was written. For about 10,000 characters from the beginning of the paper, four AI systems (Gemini, ChatGPT, Grok, and Claude) estimated a reduction in token count of about 76–89%. These results suggest the potential to reduce computational resources and energy consumption in AI processing.

## 3. Future Challenges

Future work includes further developing and applying the ArtF method for sustainable, long-term database preservation and human–AI collaboration.

## References

1. Fukuda & Omuka (1997). "Some problems to make the fine arts thesaurus database." https://www.jstage.jst.go.jp/article/jads/6/0/6_3/_pdf/-char/ja
2. JART-P (website). https://www.tulips.tsukuba.ac.jp/jart/index.html
3. Fukuda (2017). "Comprehensive Research on Genealogy of the Nobukuni Group Swordsmith." https://atomi.repo.nii.ac.jp/records/835
