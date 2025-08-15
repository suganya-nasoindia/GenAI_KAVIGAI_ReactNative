# GenAI_KAVIGAI_ReactNative
Front end React Native code using tiny llama
# device port connectivity 
# Set the OLLAMA_HOST Environment Variable
On Windows
Open Control Panel → System → Advanced System Settings → Environment Variables.
Under User variables, click New… and add:
Variable name: OLLAMA_HOST
Variable value: 0.0.0.0:11434
(This binds the server to all network interfaces on port 11434.)
Click OK, then restart your terminal or launcher, then start Ollama normally with ollama serve.

# To Check
In your phone’s browser, go to:

http://10.67.179.209:11434/api/tags

# **Allow Ollama in Windows Firewall**

Press Windows + R → type
wf.msc
→ press Enter.
(This opens Windows Defender Firewall with Advanced Security.)

In the left menu, click:
Inbound Rules

In the right menu, click:
New Rule…


In the wizard:
Rule Type → Select Port → Next
Protocol and Ports → Select TCP → Specific local ports → type:
11434
→ Next

Action → Allow the connection → Next
Profile → Check Domain, Private, Public (so it works everywhere) → Next
Name → something like:
Ollama 11434 Allow
→ Finish
# Restart ollama
ollama serve --host 0.0.0.0
