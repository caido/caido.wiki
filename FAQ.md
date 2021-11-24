### Can I change the default port?

Yes, but it is a bit complicated ([we are working on it](https://github.com/caido/caido/issues/69))
1. Run the application a first time and close it
2. Head over to your [configuration folder](#Where-is-the-configuration-located) 
3. Open `config/api.yml` file
4. Change `api_addr` to `127.0.0.1:<PORT>`

### Where is the configuration located?

| OS | Location |
|----|----------|
| Linux | `~/.local/share/caido` |
| MacOS | `/Users/<USER>/Library/Application\ Support/io.caido.Caido/` |
| Windows | `C:\\users\<USER>\AppData\Roaming\caido\Caido\data` |