
<b>Sample</b> - A value or set of values at a point in time.<br>
<b>Sampler</b> - A subsystem or operation that extracts samples from a continuous signal.<br>
<b>Sampling</b> - Measuring the value of the continuous function at every sampling interval (AKA the <b>Sampling Rate</b>).<br>
<b>Bit Rate</b> - The number of bits processed per unit of time.<br>
<b>Bit Depth</b> - The number of bits of information in each sample.<br>
<p><a href="https://en.wikipedia.org/wiki/Sampling_(signal_processing)#Speech_sampling">For most phonemes, almost all energy is contained in the 100 Hz-4kHz range allowing a sampling rate of 8 kHz</a></p>

<p><b>Data Format</b> - Represented in Java Sound by an AudioFormat object. Includes the attributes:
<ul>
   <li>Encoding Technique.
   <li>Number of Channels.
   <li>Sample Rate.
   <li>Number of bits per sample (per channel).
   <li>Frame rate.
   <li>Frame size in bytes.
   <li>Byte order (big-endian or little-endian).
</ul>