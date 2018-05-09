<h2 id="contents">Contents</h2>
<ol>
   <li><a href="#sampled-audio">Sampled Audio</a>
   <li><a href="#java-sound">Java Sound</a>
</ol>
<h2 id="sampled-audio">Sampled Audio</h4> 
<p>
<b>Sample</b> - A value or set of values at a point in time.<br>
<b>Sampler</b> - A subsystem or operation that extracts samples from a continuous signal.<br>
<b>Sampling</b> - Measuring the value of the continuous function at every sampling interval (AKA the <b>Sampling Rate</b>).<br>
<b>Bit Rate</b> - The number of bits processed per unit of time.<br>
<b>Bit Depth/Resolution</b> - The number of bits of information in each sample.<br>
<b>Amplitude</b> - Sound pressure<br>
<b>Fidelity</b> - Means 'loyalty'/'faithfulness'. How true to the original source the sampled audio is (A function of sampling rate and bit depth).<br>
A sampled sound wave plots Amplitude over time.
<p><a href="https://en.wikipedia.org/wiki/Sampling_(signal_processing)#Speech_sampling">For most phonemes, almost all energy is contained in the 100 Hz-4kHz range allowing a sampling rate of 8 kHz</a></p>
<p><a href="https://docs.oracle.com/javase/tutorial/sound/index.html">A microphone converts the acoustic signal into a corresponding analog electrical signal, and an analog-to-digital converter transforms that analog signal into a sampled digital form</a>
</p>

<h2 id="java-sound">Java Sound</h2>
<a href="https://docs.oracle.com/javase/tutorial/sound/sampled-overview.html">Most information taken directly from here</a>

<p><h3 id="data-format">Data Format</h3>
Represented in Java Sound by an AudioFormat object. Includes the attributes:
<ul>
   <li>Encoding Technique - Usually <a href="https://en.wikipedia.org/wiki/Pulse-code_modulation">Pulse-code modulation</a>.
   <li>Number of Channels.
   <li>Sample Rate.
   <li>Number of bits per sample (per channel).
   <li>Frame rate.
   <li>Frame size in bytes.
   <li>Byte order (big-endian or little-endian).
</ul>
<b>Frame</b> - Contains the data for all channels at a particular time.<br>
<b>Frame size</b> - The number of channels multiplied by the sample size in bits, divided by the number of bits in a byte<br>
</p>

<p><h3 id="file-formats">File Formats</h3>
<p>Specifies the structure of a sound file. Represented in Java Sound by an AudioFileFormat object<br>
<b>Header</b>Typically preceeds an audio file's actual audio samples. Contains information about the file's data format.<br>
AudioFileFormat objects contain:
<ul>
   <li>The file type(.wav, .aiff etc)
   <li>The file's length in bytes.
   <li>The file's length in frames.
   <li>An AudioFormat object
</ul>
</p>

<p><h3 id="mixer">Mixer</h3>
<b>Audio Device</b> - A software interface to a physical input/output device.<br>
In Java Sound, devices are represented by Mixer objects. These act as a kind of middleware between audio inputs and outputs.<br>
Physical devices aren't thought of as devices, but as ports (containing each a single audio stream) into/out of a Mixer.<br>
"A mixer is an audio device with one or more lines.</p>

<p><h3 id="line">Line</h3>
A line is an element of the path audio takes into and out of a system. Usually a path into or out of the system. Audio input and output ports are lines.<br>
<b>Clip</b> - A kind of line into which you can load audio data prior to playback, eg. a file.<br>
<b>DataLine</b> - A line that reads a real-time stream of audio data. Read in a buffer at a time.<br>
<b>TargetDataLine</b> - A mixer's output. I expect this is what will be sending the audio into the Speech Recognizer.<br>
<b>Events</b> A line generates 'events' when it opens or closes. Subinterfaces of Line can introduce other types of events. (Possibly of interest in telling the game to carry on after interpretation) DataLine has START and STOP events.</p>
<p><h3 id="audio-system">Audio System</h3>
A mixer that interfaces with the systems available 'mixers'. You can query the system to find installed audio mixers matching a specified configuration. If you like, you can skip the mixer and obtain the line directly.
</p>