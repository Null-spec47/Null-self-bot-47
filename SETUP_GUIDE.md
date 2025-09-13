# Setup Guide / सेटअप गाइड

## Installation / इंस्टॉलेशन

### Prerequisites / आवश्यकताएं
1. **Python 3.7+** installed / स्थापित
2. **Discord Account** / Discord खाता
3. **Basic Terminal Knowledge** / बेसिक टर्मिनल ज्ञान

### Step 1: Install Dependencies / चरण 1: Dependencies इंस्टॉल करें
```bash
pip install discord.py
pip install requests
pip install cryptography
pip install aiohttp
```

### Step 2: Get Discord Token / चरण 2: Discord Token प्राप्त करें

#### Method 1 / तरीका 1:
1. Open Discord in web browser / वेब ब्राउज़र में Discord खोलें
2. Press F12 to open Developer Tools / Developer Tools खोलने के लिए F12 दबाएं
3. Go to Console tab / Console टैब पर जाएं
4. Type: `window.webpackChunkdiscord_app.push([[''],{},e=>{m=[];for(let c in e.c)m.push(e.c[c])}]);m.find(m=>m?.exports?.default?.getToken!==void 0).exports.default.getToken()`
5. Copy the token (without quotes) / टोकन कॉपी करें (बिना quotes के)

#### Method 2 / तरीका 2:
1. Open Discord Desktop App / Discord Desktop App खोलें
2. Press Ctrl+Shift+I / Ctrl+Shift+I दबाएं
3. Go to Application tab / Application टैब पर जाएं
4. Go to Local Storage -> Discord / Local Storage -> Discord पर जाएं
5. Find "token" key / "token" key ढूंढें

### Step 3: Configure Bot / चरण 3: Bot कॉन्फ़िगर करें

Create a file named `config.json`:
```json
{
    "token": "YOUR_DISCORD_TOKEN_HERE",
    "prefix": "!",
    "owner_id": "YOUR_USER_ID",
    "auto_respond": true,
    "status_message": "Self Bot Active"
}
```

### Step 4: Run the Bot / चरण 4: Bot चलाएं
```bash
python self_bot.py
```

## Configuration Options / कॉन्फ़िगरेशन विकल्प

### Basic Settings / बेसिक सेटिंग्स
- **token**: Your Discord account token / आपका Discord खाता टोकन
- **prefix**: Command prefix (default: !) / कमांड प्रीफिक्स (डिफ़ॉल्ट: !)
- **owner_id**: Your Discord user ID / आपका Discord यूज़र ID

### Advanced Settings / उन्नत सेटिंग्स
- **auto_respond**: Enable auto responses / ऑटो रिस्पॉन्स सक्षम करें
- **status_message**: Custom status message / कस्टम स्टेटस संदेश
- **activity_type**: playing, listening, watching / playing, listening, watching

## Troubleshooting / समस्या निवारण

### Common Issues / सामान्य समस्याएं

#### Bot not responding / बॉट जवाब नहीं दे रहा
- Check if token is correct / जांचें कि टोकन सही है या नहीं
- Verify internet connection / इंटरनेट कनेक्शन सत्यापित करें
- Check if Discord is down / जांचें कि Discord down तो नहीं

#### Token Invalid Error / टोकन अमान्य त्रुटि
- Re-copy token from Discord / Discord से टोकन दोबारा कॉपी करें
- Remove any extra spaces / अतिरिक्त spaces हटाएं
- Make sure token is from correct account / सुनिश्चित करें कि टोकन सही खाते से है

#### Permission Errors / अनुमति त्रुटि
- Run as administrator / व्यवस्थापक के रूप में चलाएं
- Check file permissions / फाइल अनुमतियां जांचें
- Install Python packages with --user flag / --user flag के साथ Python packages इंस्टॉल करें

### Getting Help / सहायता प्राप्त करना
1. Check the documentation / डॉक्युमेंटेशन देखें
2. Read error messages carefully / त्रुटि संदेश ध्यान से पढ़ें
3. Create an issue in repository / रिपॉजिटरी में issue बनाएं

## Security Tips / सुरक्षा सुझाव

### Protect Your Token / अपना टोकन सुरक्षित रखें
- Never share your token / अपना टोकन कभी साझा न करें
- Don't paste token in public / टोकन को public में paste न करें
- Use environment variables / environment variables का उपयोग करें

### Safe Usage / सुरक्षित उपयोग
- Don't spam servers / सर्वर को spam न करें
- Respect Discord ToS / Discord ToS का सम्मान करें
- Use responsibly / जिम्मेदारी से उपयोग करें

---
**Warning**: Self-bots violate Discord Terms of Service. This is for educational purposes only.

**चेतावनी**: स्व-बॉट Discord की सेवा शर्तों का उल्लंघन करते हैं। यह केवल शैक्षिक उद्देश्यों के लिए है।