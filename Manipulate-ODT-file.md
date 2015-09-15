# Extract ODT file content
ODT file is simply a zip file. To extract, do the following:

```
cp YOUR_FILE.odt YOUR_FILE.zip
unzip YOUR_FILE.zip
```

YOUR_FILE.zip extracted will look like the following:
```
.
├── content.xml
├── META-INF
│   └── manifest.xml
├── meta.xml
├── mimetype
├── settings.xml
└── styles.xml
```

# Reconstruct ODT file