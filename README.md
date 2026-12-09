# 📌 Archive Safari Tabs – Apple Shortcuts

*A powerful Apple Shortcut to automatically save, organize, and archive your Safari tabs into Evernote, Apple Notes, Markdown, or email.*

---

## 📖 Overview  
This **Apple Shortcut** allows you to quickly archive all open Safari tabs into a structured note or file. It is designed to improve workflow efficiency by reducing tab clutter while ensuring important links are saved.

---

## ✨ Features  
✅ **Saves all open Safari tabs** with titles and URLs  
✅ **Exports to multiple destinations:**  
   - 📒 Evernote  
   - 📝 Apple Notes  
   - ✉️ Email  
   - 📂 Markdown file  
✅ **Optionally close all tabs after archiving**  
✅ **Auto-categorizes tabs based on keywords or domains**  
✅ **Can run manually or on a schedule (e.g., weekly auto-save)**  

---

## Markdown readback test (macOS)

**Archive Safari Tabs — Markdown Readback Test** is a separate test copy for the Markdown export. It captures the titles and full URLs of two disposable Safari tabs, writes a new `.md` file, and compares the saved file byte for byte with the expected Markdown before offering to close any tabs. The iCloud link below is for the original shortcut. Use the steps here to recreate the test copy in macOS Shortcuts.

### Wire the test copy

1. Duplicate the shortcut and set **Find Tab** to **URL contains** `safari-readback-test-5-`. Keep the tab objects from **Find Tab** for the optional close branch.
2. For each captured tab, put its title and URL on separate lines. Use **Combine Text** with **New Lines** to build the export text.
3. Add **Run Shell Script** immediately after **Combine Text**. Select **zsh**, set **Input** to **Combined Text**, and pass it **to stdin**. The example below uses `~/Documents/Safari Tab Archives`. Set `archive_dir` to your preferred destination.
4. After the script, add **Choose from Menu** with **Keep tabs open** and **Close verified tabs**. Leave the keep-open branch empty. Put the closing loop entirely inside **Close verified tabs**, repeat over the captured tab objects, and pass **Repeat Item** to **Close Tab**. Keep the test copy focused on Markdown so it can run without creating notes or sending email.

```zsh
# Stop on unhandled errors and refuse to overwrite an existing archive.
set -eu
setopt noclobber

archive_dir="$HOME/Documents/Safari Tab Archives"
test_url_a='https://example.com/?safari-readback-test-5-a'
test_url_b='https://example.org/?safari-readback-test-5-b'

# Read Combined Text from Shortcuts.
captured_text="$(/bin/cat)"

# Require both full URLs as separate lines before creating a file.
for url in "$test_url_a" "$test_url_b"; do
  if ! /usr/bin/printf '%s\n' "$captured_text" | /usr/bin/grep -Fqx -- "$url"; then
    /usr/bin/printf 'Export stopped. Capture is missing %s\n' "$url" >&2
    exit 1
  fi
done

# Put a fresh export ID in the filename and a hidden Markdown comment.
export_id="$(/usr/bin/uuidgen)"
expected="$(/usr/bin/printf '# Safari Tabs\n\n<!-- export-id: %s -->\n\n%s' "$export_id" "$captured_text")"
out="$archive_dir/Safari-tabs-$export_id.md"

/bin/mkdir -p "$archive_dir"
umask 077
/usr/bin/printf '%s\n' "$expected" > "$out"

# Reopen the exact destination and compare it with the expected bytes.
# Use the same printf format so both sides include the final newline.
if ! /usr/bin/cmp -s "$out" <(/usr/bin/printf '%s\n' "$expected"); then
  /usr/bin/printf 'Markdown verification failed. Tabs were left open.\n' >&2
  exit 1
fi

# Return the verified file path. Shortcuts can now show the close menu.
/usr/bin/printf '%s\n' "$out"
```

### Test Case 5

1. Open only `https://example.com/?safari-readback-test-5-a` from the test pair and run the shortcut. It should report the missing second URL and stop before the close menu.
2. Open `https://example.org/?safari-readback-test-5-b` in a second tab. Run the shortcut again and choose **Keep tabs open**.
3. Open the new `Safari-tabs-<export-id>.md` from the destination folder. Confirm both full URLs are present and both Safari tabs are still open.

The one-tab run stopped before the close menu. In the two-tab run, the saved file was reopened in Finder and both full URLs were confirmed. Both Safari tabs stayed open. The close loop was inspected in Shortcuts and was not run.

Thanks to Zeyang Shi for suggesting that the shortcut reopen and verify the Markdown archive before offering to close tabs.

---

## 📂 Installation  

1. **Download the Shortcut**: [[iCloud Link to Shortcut](https://www.icloud.com/shortcuts/2a703bef8aa141cba57533649950ba62)]  
2. Open the **Shortcuts** app on your iPhone/iPad/Mac.  
3. Tap **"Add Shortcut"** to import it.  
4. *(Optional)* Customize the **destination options** in the Shortcut settings.  

---

## 🛠️ Setup & Configuration  

### 1️⃣ Choose Your Save Location  
By default, the shortcut prompts you to select where to save tabs. Options include:
- **Evernote** (Appends to an existing note)
- **Apple Notes** (Creates a timestamped note)
- **Email** (Sends the tabs to your inbox)
- **Markdown File** (Saves to iCloud Drive)

You can modify this behavior by editing the **"Choose from List"** action.

### 2️⃣ Auto-Categorize Tabs  
The shortcut includes logic to **sort tabs by domain or keyword**, such as:
- 🎥 YouTube, Netflix → *Videos category*  
- 📚 Research papers → *Academic category*  
- 📰 News sites → *News category*  

Modify the **"If URL contains"** conditions to customize this feature.

### 3️⃣ Automate Weekly Tab Archiving  
To set up an **automatic weekly backup**:  
1. Open **Shortcuts > Automations**  
2. Create a **Time of Day** automation (e.g., every Sunday at 8 PM)  
3. Select **"Run Shortcut"** → Choose **Archive Safari Tabs**  

---

## 📸 Screenshots  
- [ ] *(Attach screenshots of the Shortcut in action.)*  

---

## 🚀 Future Enhancements  
- [ ] **Tag support** for better organization  
- [ ] **Save directly to Obsidian** via Markdown  
- [ ] **Sync with Pocket or Raindrop.io**  

---

## 📜 License  
This project is licensed under the **MIT License**. Feel free to use, modify, and improve!

---

## 👨‍💻 Contributing  
Pull requests are welcome! If you’d like to contribute:  
1. Fork the repository  
2. Make your changes  
3. Submit a PR  

---

## 📬 Contact & Feedback  
For suggestions or issues, feel free to reach out via **GitHub Issues** or email me at **almahme000@gmail.com**.
