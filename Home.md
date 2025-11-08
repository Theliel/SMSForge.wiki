<html>
<body>
<!--StartFragment--><h1 data-pm-slice="1 3 []">⚠️ ATTENTION: Root Access Required</h1><p><strong>SMS Forge</strong> is an advanced Android application designed for technical users, developers, and mobile security researchers.</p><br>

<h2>🔑 Key Requirement</h2><p><strong>SMS FORGE REQUIRES ROOT ACCESS</strong> (Aka Superuser privileges) on your Android device to function. If your device is not rooted, SMS Forge will not be able to access the internal modem, and therefore will not be able to send any type of SMS, not even standard SMS.</p><br>

<h2>⚙️ How It Works: Why Root is Necessary</h2>

<h3>The Android Limitation</h3>

<p>Android, in its modern versions, <strong>does not provide any accessible public API for sending SMS messages via PDU (Protocol Data Unit)</strong>. These low-level APIs were removed from the SDK a long time ago. Previous applications attempting PDU injection often relied on frameworks like <strong>Xposed</strong>, intercepting internal system calls and injecting the PDU at that moment.</p>

<h3>My Solution: Direct Modem Access</h3>

<p><strong>SMS Forge</strong> takes a radically different and more direct approach:</p>
<ol>
<li><p><strong>Direct Modem Communication:</strong> SMS Forge uses Root permissions to gain access to low-level modem device (typically under <code>/dev/*</code> or similar paths). This is the key that unlocks the modem.</p></li><li><p><strong>AT Command Execution:</strong> It sends low-level <strong>AT Commands</strong> (Attention Commands) to the modem, instructing it to prepare for a custom message transmission.</p></li>
<li><p><strong>PDU Injection:</strong> The application calculates and generates a highly customized <strong>PDU</strong> string containing all message parameters (sender, receiver, validity, flags, content, etc.).</p></li>
<li><p><strong>Raw Transmission:</strong> The generated PDU is injected directly into the modem via the privileged device file, <strong>bypassing the standard Android SMS framework entirely</strong>. This grants fine-grained control over the message properties.</p></li>
</ol>

<p>This method allows for functionalities like Class 0 (Flash) messages, MWI (Message Waiting Indicator) control, custom validity periods, and other advanced TP-Layer manipulation that are strictly forbidden or inaccessible through standard Android development.</p>
<ul><li><p><strong>Future Note:</strong> I'm actively investigating methods to support PDU access on certain devices <strong>without requiring Root</strong> by exploiting specific modem access points.</p>
</li></ul><br>

<h2>🌟 Core Capabilities (Full Version)</h2>
<p>SMS Forge provides unparalleled control over the SMS protocol:</p>
<ul>
<li><p><strong>Modem Selection:</strong> Choose the specific communication port (<code>/dev/...</code>) for AT commands.</p></li>
<li><p><strong>Message Type Control:</strong> Send custom message classes (Class 0 to Class 4).</p></li>
<li><p><strong>Replace Mesage:</strong> Send custom message which can be overwritten/rewritten later.</p></li>
<li><p><strong>MWI Support:</strong> Toggle Message Waiting Indicator messages via DCS or UDH.</p></li>
<li><p><strong>Advanced Flags:</strong> Utilize flags like <strong>Silent</strong>, <strong>Auto-Delete</strong>, and <strong>Reply Path</strong>.</p></li>
<li><p><strong>RAW PDU:</strong> It allows you to send virtually any type of SMS via its PDU (Hexadecimal String). Note that the PDU will be processed directly to the baseband; if it is incorrectly formatted, contains errors, or has any other issues, the behavior may be unpredictable..</p></li>
<li><p><strong>PDU Header Configuration:</strong> Full control over Service Center Address, Validity Period, TP-PID, TP-MR, and TP-SRR.</p></li>
</ul><br>

<h2>🗺️ Wiki Navigation</h2>
<table style="width:100%; border-collapse: collapse; border: 1px solid #ddd;">
    <thead>
        <tr style="background-color: #f2f2f2;">
            <th style="padding: 10px; border: 1px solid #ddd; text-align: left; width: 30%;">Section</th>
            <th style="padding: 10px; border: 1px solid #ddd; text-align: left;">Description</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td style="padding: 10px; border: 1px solid #ddd;"><strong><a href="https://github.com/Theliel/SMSForge/wiki/01.-User-Guide">User Guide</a></strong></td>
            <td style="padding: 10px; border: 1px solid #ddd;">Step-by-step instructions for using the application's interface and features.</td>
        </tr>
        <tr>
            <td style="padding: 10px; border: 1px solid #ddd;"><strong><a href="https://github.com/Theliel/SMSForge/wiki/02.-Core-Concepts">Core Concepts</a></strong></td>
            <td style="padding: 10px; border: 1px solid #ddd;">Simple explanations of key terms like PDU, AT Commands, TP-PID, MWI, and SMS Classes.</td>
        </tr>
        <tr>
            <td style="padding: 10px; border: 1px solid #ddd;"><strong><a href="https://github.com/Theliel/SMSForge/wiki/03.-Compatibility">Compatibility</a></strong></td>
            <td style="padding: 10px; border: 1px solid #ddd;">Detailed guide on selecting the correct modem device and troubleshooting compatibility issues. <strong>(Critical for first-time setup)</strong></td>
        </tr>
        <tr>
            <td style="padding: 10px; border: 1px solid #ddd;"><strong><a href="https://github.com/Theliel/SMSForge/wiki/04.-FAQ-&-Known-Issues">FAQ & Known Issues</a></strong></td>
            <td style="padding: 10px; border: 1px solid #ddd;">Answers to frequently asked questions about licensing, usage, and known issues.</td>
        </tr>
        <tr>
            <td style="padding: 10px; border: 1px solid #ddd;"><strong><a href="https://github.com/Theliel/SMSForge/wiki/05.-Privacy-Policy,-Data-and-Permissions">Privacy Policy, Data and Permissions</a></strong></td>
            <td style="padding: 10px; border: 1px solid #ddd;">Everything about privacy policy, data collection and retention, and permissions exposed</td>
        </tr>
        <tr>
            <td style="padding: 10px; border: 1px solid #ddd;"><strong><a href="https://github.com/Theliel/SMSForge/wiki/06.--Terms-of-Service-and-EULA">Terms of Service and EULA</a></strong></td>
            <td style="padding: 10px; border: 1px solid #ddd;">ToS and EULA, as the section itself specifies</td>
        </tr>
    </tbody>
</table>

<br>
<h2>🔗 Download &amp; Support</h2><p>SMS Forge is available for free testing on the Google Play Store (Basic SMS functionality only). Full features require an In-App Purchase.</p><ul>
<li><p><strong><a href="https://play.google.com/store/apps/details?id=es.theliel.smsforge">[Download on Google Play]</a></strong></p></li>
<li><p><strong><a href="https://github.com/Theliel/SMSForge/issues">[Report an Issue on GitHub]</a></strong></p></li>
<!--EndFragment-->
</body>
</html>
