<h2>Basic Terms</h2>
<p><b>Phone</b> - A context-less unit of sound.</p>
<p><b>Senone</b> - A contextual unit of sound.</p>
<p><b>Model</b> - Most probable feature vector. Used to optimize the comparison of a senone with every possible senone.</p>
<p><b>Acoustic Model</b> - Contains acoustic properties for each possible senone.</p>
<p><b>Phonetic Dictionary</b> - A mapping from words to phones.</p>
<p><b>Language Model</b> - Defines which words could follow previously recognized words.</p>
<br>
<h2>Contents</h2>
<a href=#language-model>1. Building a Language Model</a><br>
<a href=#dictionary>2. Creating a Dictionary</a><br>
<a href=#neural-machine-translation>3. Neural Machine Translation</a><br>
<br>
<h2 id="language-model">Building a Language Model</h2>
<a href="https://cmusphinx.github.io/wiki/tutoriallm/">Info from here</a><br>
<p>The language model tells the decoder which sequences of words are possible to recognize.</p>
<p><b>Grammars (Formal Language Theory)</b> - Rules of how valid strings are formed from a language.  No context, just form.</p>
<p><b>JSFG</b> - Java Speech Grammar Format. A textual representation of grammars. (<a href="https://www.w3.org/TR/jsgf/">Documentation</a>)</p>
<br>
<h2 id="dictionary">Creating a Dictionary</h2>
<p><b>Grapheme</b> - Smallest unit of a writing system of any given language. eg: letters, numbers, punctuation</p>
<p><b>Phoneme</b> - A unit of sound.</p>
<p><b>g2p-seq2seq</b> - Grapheme-to-Phoneme Sequence-to-Sequence toolkit.</p>
<p>A phonetic dictionary provides the system with a mapping of vocabulary words to sequences of phonemes.</p>
<br>
<h2 id="neural-machine-translation">Neural Machine Translation</h2>
<a href="https://www.tensorflow.org/tutorials/seq2seq">Info from here</a><br>
<p><b>Tensorflow</b> - Machine learning framework developed by Google. Supports NMT (Neural Machine Translation)</p>
<p><b>Thought Vector</b> - <a href="https://deeplearning4j.org/thoughtvectors">Typically a vector of 300-500 numbers that represent a word.</a><br>
The word is embedded in a vector space using a shallow (one hidden layer) neural network, which generates the word's context through repeated guesses.</p>
<p>NMT first reads the source sentence with an encoder to build a thought vector, then processes the vector with a decoder to emit a translation.</p>
<p><b>Recurrent Neural Network (RNN)</b> - <a href="http://colah.github.io/posts/2015-08-Understanding-LSTMs/">Neural networks with loops in them to allow previous information to persist.</a></p>
<p><b>Long Short Term Memory Network (LSTM)</b> - A special kind of RNN capable of learning long-term dependencies.</p>
<p>Usually an RNN is used as both the encoder and decoder. The encoder simply consumes the input source words but the decoder processes the target sentence and predicts the next words.</p>
<p><b>Tensor</b> - <a href="https://web2.ph.utexas.edu/~jcfeng/notes/Tensors_Poor_Man.pdf">"A tensor is a mathematical construction that "eats" a bunch of vectors and "spits out" a scalar.</a><br>
A tensor consists of a set of primitive values shaped into an array of any number of dimensions. A tensor's rank is its number of dimensions, while its shape is a tuple of integers specifying the array's length along each dimension.</p>
<p>At the bottom layer, the encoder and decoder RNNs recieve as input the following: the source sentence, then a boundary marker which indicates the transition from the encoding to the decoding mode, and the target sentence.</p>
<p><b>Time Major</b> - Tensor orientation with time as the 0 axis.</p>
<p><b>Embedding</b> - <a href="https://www.tensorflow.org/programmers_guide/embedding">An embedding is a mapping from discrete objects, such as words, to vectors of real numbers.</a><br>
These vectors have no inherent meaning, it's the overall patterns of location and distance between vectors that machine learning takes advantage of.</p>
<p>The model must first look up the source and target embeddings to retrieve the corresponding word representations.</p>
<p><b>Encoder</b> - For source language.<br>
<b>Decoder</b> - For target language.</p>
<br>