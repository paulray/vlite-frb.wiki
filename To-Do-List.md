This page is an initial list of things to do and features to add. We can use it to organize who is doing what.

* Unassigned
 * Add periodic dumping of diagnostics to GPU code.  Want to be able to see the bandpass, and collect statistics on peaks vs. S/N and DM, etc.
 * Work out plan for DM trials and downsampling for pipeline
 * Work out plan for combining information from multiple antennas that are connected to different nodes
 * After initial pipeline is running, add GPU-based convolutions to search for pulses of various widths (as in single_pulse_search.py)
 * After initial pipeline is running, add incoherent summation of both antennas connected to the node
 * Consider improving FFT-based channelization algorithm. At least using a window function to improve channel isolation would be good.

* Emil
 * Get initial version of pipeline running in real time.  Initial functionality includes reading from the ring buffer, copying from host to GPU memory, converting to filter bank, summing polarizations, doing dedispersion transform, and simple search for high S/N pulses in output time series'.
 * Run pipeline on DIFX nodes and check CPU and memory utilization and any interference with DIFX. Maybe also check GPU temperatures.

* Julia
 * Reader and Writer: If connection with Messenger is lost, go back to listening for connection.
 * Messenger: Before sending a command to Reader and Writer, check that the command socket is still open. If it's not, try to reestablish connection. If only the Reader of a Reader/Writer pair has gone down, send a STOP to the Writer of the pair; send START to both after the Reader is back up. 
 * A daemon process to check that Messenger and all Reader and Writers are running and restart an instance if it has gone down. This daemon will need to run on all difx nodes and start at boot. 
 * Messenger: send START to Reader and Writer on receiving an on-source alert; send STOP on receiving an off-source alert. (To try only if it turns out there's unmanageable RFI during slewing. Problems with alerts: the antenna-to-difx node mapping has to be reliably maintained at all times, not sure how this can be done automatically; alerts can occur at the wrong time, e.g. a stray off-source alert during an observation, or a mess of on-source/off-source alerts at the start and end of slewing.)

* Fernando

* Paul
