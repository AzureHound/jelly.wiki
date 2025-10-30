## Starting Jelly

```sh
jelly
```

## Main Menu

| Option | Description |
|--------|-------------|
| 🍿 **Continue Watching** | Resume interrupted movies/shows from exact position |
| 📺 **Next Up** | View next unwatched episodes in your series |
| 🔍 **Search** | Find content across all libraries by name |
| 📂 **Libraries** | Browse and navigate by library folder |
| ⚙️ **Settings** | Edit configuration file |

## Navigation

- **Arrow Keys**: Move up/down through options
- **Enter**: Select option or play media
- **Esc**: Go back to previous menu
- **Type**: Filter/search results in fzf

## Browsing Content

### Movies
Select library → Browse movies → Select movie → Play

### TV Shows
Select library → Browse series → Select season → Select episode → Play

### Single-Season Shows
Automatically skips season selection menu, shows episodes directly

## Playback Features

- **Resume**: Automatically resumes from last position
- **Choose Start Point**: If partially watched, prompted to resume or start from beginning
- **Progress Tracking**: Position auto-saves every 2 seconds
- **Auto-Mark Watched**: Marks complete when reaching 95% (configurable)

## Search

- Search across **all libraries** with one query
- Results show library name
- Navigate same as library browsing
- Use fzf to filter/narrow results

## Tips

- Use fzf fuzzy search to quickly find content (type partial names)
- Enable `media_preview=yes` in config to see cover images while browsing
- Adjust `mark_continue_percentage` if resume position saves too early/late