The DiSEqC switches that are supported are:
  - Commited
  - Uncommited
  - Cascade<br>
    Use 'src=' parameter for cascading switches<br>
    src parameter should be: src >= 1 and <= 255<br>
    Because src starts with 1 we should add 1 before sending it with the RTSP/HTTP request<br><br>
    src bits:  7 - 6 - 5 4 3 2 - 1 0
    - bits 1 0 = for the 'normal' (commited) 4 way switches
      - so in total 4 inputs
    - bits 5 4 3 2 = for the DiSEqC 1.1 (uncommited) 16 way switches
      - so in total 16 inputs
    - bit 6 = in which order the DiSEqC command should be send
      - 0 means _commited_ first then _uncommited_ switch commands
      - 1 means _uncommited_ first then _commited_ switch commands
    - bit 7 = for sending tone burst (Monoblock LNBs) on the last command
      - 0 means do **not** send tone burst
      - 1 means send tone burst

- In the section 'DiSEqC Configuration' there are:
  - 'Number of Switch Inputs' -- _specifies how many inputs (LNBs) this switch has. When set to 1, all inputs will use the same LNB._
  - 'Repeat DiSEqC' -- _specifies how many times the DiSEqC command should be repeated_
  - 'Delay before write' -- _specifies the time to wait after 18V is set and before sending DiSEqC command_
  - 'Delay after write' -- _specifies the time to wait after sending DiSEqC command and before 13V is set back_
  - **_When having difficulties getting a signal lock, try increasing<br>`'Delay before write'` and `'Delay after write'` to 100 or more_**
