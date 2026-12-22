### 1 Operator (Low)

- **Payload tested:** `192.168.1.17 || ipconfig`
- **Executed command:** `ping  192.168.1.17 || ipconfig`
- **Observation:** Only the `ping` output is displayed; `ipconfig` is not executed.
![Low 1](assets/ci1.png)
**Reason:**
In shell logic, `||` is a logical OR operator. The second command is executed **only if the first command fails** (returns a non-zero exit status). Since `ping 192.168.1.17` succeeded (`Received = 4, Lost = 0`), the shell short-circuits and skips `ipconfig`.

**To execute the injected command successfully:**
- Use pipe: `192.168.1.17 | ipconfig`
- Use logical AND: `192.168.1.17 && ipconfig`
- Force the first command to fail: `192.168.1.99 || ipconfig`

This confirms the input is still interpreted by the shell, but command execution depends on the shell operator semantics.

### 2 Operator (Medium)
    Blocked characters: && and ; (removed via str_replace)

    Payload tested: 192.168.1.17 | tasklist

    Executed command: ping 192.168.1.17 | tasklist

    Observation: tasklist executes and lists all running Windows processes.
![ci medium](assets/ci2.png)
Reason:
The Medium filter only strips && and ;. The pipe character | is not in the blacklist, so str_replace() leaves the input unchanged. The shell still interprets | as a command separator and runs tasklist.

Other bypasses at Medium:
    Single &: 192.168.1.17 & whoami
    Logical OR: 192.168.1.17 || ipconfig

   ### 2 Operator (High)
Payload tested: 192.168.1.17|systeminfo
Executed command: ping 192.168.1.17|systeminfo
Observation: systeminfo is executed and its output is returned in the response.
![ci high](assets/ci3.png)
  Reason:
The High filter strips | (pipe followed by a space) using str_replace(), along with &, ;, ||, -, $, (, ), and backticks. Because the payload uses | without a space before the next command, the substring | is not present and the filter does not remove it. The shell still interprets | as a pipe operator and executes systeminfo.

Other bypasses at High:

    192.168.1.17|whoami

    192.168.1.17|dir

    192.168.1.17|tasklist