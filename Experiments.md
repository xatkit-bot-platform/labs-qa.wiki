# Question Answering in short texts (< 512 tokens)

## Example 1

Extracted from https://www.ducksters.com/history/civil_rights/

Civil rights are basic rights that every citizen has under the laws of the government. In the United States the civil rights of each individual citizen are protected by the Constitution. Civil rights for every person means that regardless of gender, skin color, religion, nationality, age, disability, or religion, a person should not be discriminated against. Civil rights include the right to free speech, privacy, religion, assembly, a fair trial, and freedom of thought.

| Question | ktrapeznikov/albert-xlarge-v2-squad-v2 | twmkn9/albert-base-v2-squad2 | mrm8488/bert-tiny-5-finetuned-squadv2 | bert-large-uncased-whole-word-masking-finetuned-squad | distilbert-base-cased-distilled-squad |
|-----|-----|-----|-----|-----|-----|
|What are civil rights? | 99 | 99 | 100 | 100 | 100 |
|What does civil rights mean? | 100 | 100 | 101 | 101 | 101 |
|What are examples of civil rights? | 101 | 101 | 102 | 102 | 102 |

| Question | ktrapeznikov/albert-xlarge-v2-squad-v2 | twmkn9/albert-base-v2-squad2 | mrm8488/bert-tiny-5-finetuned-squadv2 | bert-large-uncased-whole-word-masking-finetuned-squad | distilbert-base-cased-distilled-squad |
|-----|-----|-----|-----|-----|-----|
|What are civil rights? | basic rights that every citizen has under the laws of the government | basic rights that every citizen has under the laws of the government | right to free speech, privacy, religion, assembly, a fair trial, and freedom of thought | basic rights that every citizen has under the laws of the government | basic rights that every citizen has under the laws of the government | 
|What does civil rights mean? | regardless of gender, skin color, religion, nationality, age, disability, or religion, a person should not be discriminated against | regardless of gender, skin color, religion, nationality, age, disability, or religion, a person should not be discriminated against | regardless of gender, skin color, religion, nationality, age, disability, or religion, a person should not be discriminated against. civil rights include the right to free speech, privacy, religion, assembly, a fair trial, and freedom of thought | basic rights that every citizen has under the laws of the government. in the united states the civil rights of each individual citizen are protected by the constitution. civil rights for every person means that regardless of gender, skin color, religion, nationality, age, disability, or religion, a person should not be discriminated against | basic rights that every citizen has under the laws of the government. In the United States the civil rights of each individual citizen are protected by the Constitution. Civil rights for every person means that regardless of gender, skin color, religion, nationality, age, disability, or religion, a person should not be discriminated against | 
|What are examples of civil rights? | free speech, privacy, religion, assembly, a fair trial, and freedom of thought | free speech, privacy, religion, assembly, a fair trial, and freedom of thought | right to free speech, privacy, religion, assembly, a fair trial, and freedom of thought | free speech, privacy, religion, assembly, a fair trial, and freedom of thought | the right to free speech, privacy, religion, assembly, a fair trial, and freedom of thought | 

## Example 2

Extracted from https://www.ducksters.com/biography/artists/pablo_picasso.php

Pablo Picasso grew up in Spain where he was born on October 25, 1881. His father was a painter and art teacher. Pablo liked to draw from an early age. Legend has it that his first word was "piz", short for "pencil" in Spanish. It soon became apparent that Pablo had little interest in school, but was an extremely talented artist.

When he was fourteen Pablo attended a famous art school in Barcelona. A few years later he went to another school in Madrid. However, Pablo was bored with the classic teachings of art school. He didn't want to paint like people hundreds of years ago. He wanted to create something new.

In 1901, Pablo's close friend Carlos Casagemas committed suicide. Pablo became very sad. Around the same time he began painting in Paris. For the next four years his paintings were dominated by the color blue. Many of the subjects were sad and somber looking. He painted people with elongated features and faces. Some of his paintings from this period include Poor People on the Seashore and The Old Guitarist.

| Question | ktrapeznikov/albert-xlarge-v2-squad-v2 | twmkn9/albert-base-v2-squad2 | mrm8488/bert-tiny-5-finetuned-squadv2 | bert-large-uncased-whole-word-masking-finetuned-squad | distilbert-base-cased-distilled-squad |
|-----|-----|-----|-----|-----|-----|
|Who is Pablo Picasso? | 226 | 226 | 223 | 223 | 225 |
|Where is Picasso from? | 226 | 226 | 223 | 223 | 225 |
|When did he went to school? | 228 | 228 | 225 | 225 | 227 |
|Who committed suicide? | 225 | 225 | 222 | 222 | 224 |
|What did he paint? | 226 | 226 | 223 | 223 | 225 |

| Question | ktrapeznikov/albert-xlarge-v2-squad-v2 | twmkn9/albert-base-v2-squad2 | mrm8488/bert-tiny-5-finetuned-squadv2 | bert-large-uncased-whole-word-masking-finetuned-squad | distilbert-base-cased-distilled-squad |
|-----|-----|-----|-----|-----|-----|
|Who is Pablo Picasso? | painter and art teacher. pablo liked to draw from an early age. legend has it that his first word was "piz", short for "pencil" in spanish. it soon became apparent that pablo had little interest in school, but was an extremely talented artist | an extremely talented artist | his father | his father was a painter and art teacher | His father was a painter and art teacher | 
|Where is Picasso from? | spain | spain | spain | spain | Spain | 
|When did he went to school? | when he was fourteen | a few years later he went to another school in madrid | october 25, 1881 | fourteen | fourteen | 
|Who committed suicide? | carlos casagemas | carlos casagemas | carlos casagemas | carlos casagemas | Carlos Casagemas | 
|What did he paint? | people with elongated features and faces | people with elongated features and faces | like people hundreds of years ago | people with elongated features and faces | people with elongated features and faces | 


## Example 3

Extracted from https://www.sciencedirect.com/science/article/pii/S1878535217300990

Nanotechnology is a known field of research since last century. Since “nanotechnology” was presented by Nobel laureate Richard P. Feynman during his well famous 1959 lecture “There’s Plenty of Room at the Bottom” (Feynman, 1960), there have been made various revolutionary developments in the field of nanotechnology. Nanotechnology produced materials of various types at nanoscale level. Nanoparticles (NPs) are wide class of materials that include particulate substances, which have one dimension less than 100 nm at least (Laurent et al., 2010). Depending on the overall shape these materials can be 0D, 1D, 2D or 3D (Tiwari et al., 2012). The importance of these materials realized when researchers found that size can influence the physiochemical properties of a substance e.g. the optical properties. A 20-nm gold (Au), platinum (Pt), silver (Ag), and palladium (Pd) NPs have characteristic wine red color, yellowish gray, black and dark black colors, respectively. Fig. 1 shows an example of this illustration, in which Au NPs synthesized with different sizes. These NPs showed characteristic colors and properties with the variation of size and shape, which can be utilized in bioimaging applications (Dreaden et al., 2012). As Fig. 1 indicates, the color of the solution changes due to variation in aspect ratio, nanoshell thickness and % gold concentration. The alteration of any of the above discussed factor influences the absorption properties of the NPs and hence different absorption colors are observed.

NPs are not simple molecules itself and therefore composed of three layers i.e. (a) The surface layer, which may be functionalized with a variety of small molecules, metal ions, surfactants and polymers. (b) The shell layer, which is chemically different material from the core in all aspects, and (c) The core, which is essentially the central portion of the NP and usually refers the NP itself (Shin et al., 2016).

| Question | ktrapeznikov/albert-xlarge-v2-squad-v2 | twmkn9/albert-base-v2-squad2 | mrm8488/bert-tiny-5-finetuned-squadv2 | bert-large-uncased-whole-word-masking-finetuned-squad | distilbert-base-cased-distilled-squad |
|-----|-----|-----|-----|-----|-----|
|Who invented nanotechnology? | 462 | 462 | 438 | 438 | 459 |
|What are nanoparticles? | 464 | 464 | 439 | 439 | 460 |
|Which are the applications of nanoparticles? | 467 | 467 | 442 | 442 | 463 |
|What is the core of a nanoparticle? | 467 | 467 | 443 | 443 | 464 |

| Question | ktrapeznikov/albert-xlarge-v2-squad-v2 | twmkn9/albert-base-v2-squad2 | mrm8488/bert-tiny-5-finetuned-squadv2 | bert-large-uncased-whole-word-masking-finetuned-squad | distilbert-base-cased-distilled-squad |
|-----|-----|-----|-----|-----|-----|
|Who invented nanotechnology? | richard p. feynman | richard p. feynman | richard p. feynman | richard p. feynman | Richard P. Feynman | 
|What are nanoparticles? | wide class of materials that include particulate substances | particulate substances | wide class of materials that include particulate substances | wide class of materials that include particulate substances | particulate substances | 
|Which are the applications of nanoparticles? | bioimaging applications | [CLS] | wide class of materials that include particulate substances | bioimaging applications | bioimaging | 
|What is the core of a nanoparticle? | essentially the central portion of the np | [CLS] | shell layer | the central portion | [CLS] | 

# Question answering in medium texts (< 1024 tokens)

# Question Answering in large texts (> 1024 tokens)