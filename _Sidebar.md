# Configuration

## First Run

Run `jelly` for the first time. It automatically creates a config file at `~/.config/jelly/config`.

## Edit Config


```sh
vim ~/.config/jelly/config
```

```sh
nano ~/.config/jelly/config
```

## Set Your Details

```sh
server=http://192.168.1.100:8096
api_key=your_api_key_here
```

Replace with your actual Jellyfin server URL and API key.

## Config Options

| Option | Description | Default |
|--------|-------------|---------|
| `server` | Jellyfin server URL with port | Required |
| `api_key` | Your Jellyfin API key | Required |
| `editor` | Text editor (vim, nano, code) | vim |
| `media_preview` | Show cover images (yes/no) | yes |
| `player` | Media player (mpv, iina) | Auto-detect |
| `mark_continue_percentage` | % watched to save resume position | 5 |
| `mark_watched_percentage` | % watched to mark complete | 95 |

## Get API Key

1. Log in to Jellyfin as **Admin**
2. Go to **Dashboard** → **API Keys**
3. Click **+**, add description, click **Generate**
4. Copy the key into `api_key=`

## Done

Save and run `jelly` again to start!
