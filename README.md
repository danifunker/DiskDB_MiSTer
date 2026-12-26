# DiskDB

The list of disks that [DiskFetch](https://github.com/danifunker/DiskFetch_MiSTer) offers on a MiSTer. It holds descriptions and links; the disks themselves are on archive.org.

| Path | What |
|---|---|
| `packages/` | One file per download |
| `groups.yaml` | Cores that can use the same disks |
| `overlays/` | Each core's slots and default NVRAM |
| `cores.json` | Computer cores from the MiSTer wiki, refreshed weekly |
| `db.json` | Built from the above; what the MiSTer reads |

## Adding a download

1. Upload the file to archive.org, as a zip or as it is.
2. Add a file to `packages/<core folder>/`:

   ```yaml
   id: alpha-nt4-tse
   title: "Windows NT 4.0 Terminal Server (Alpha)"
   description: "Windows NT 4.0 Terminal Server for Alpha with its NVRAM file."
   cores: [DecAlphaStation200]
   item: mister-decalpha                # archive.org item
   files:
     - path: "Windows/NT4TSE_2GB.zip"   # a zip: list what to take out of it
       extract:
         - member: "NT4TSE_2GB.img"
           slot: disk0
     - path: "Windows/nt4tse.nvr"       # not a zip: give its slot
       slot: nvram
       as: "NT4TSE_2GB.nvr"             # optional: save under another name
   ```

   When several cores can use the same disk, name a group from `groups.yaml` in place of `cores`, for example `groups: [mac-68k]`. You can use both, for a group plus one more core. Put the file in a folder named after the group.

   List the main disk first. `notes:` shows a highlighted line in the menu, and `mirrors:` under a file lists full addresses of identical copies.
3. Open a pull request. `db.json` is rebuilt for you: sizes and checksums are filled in, and mistakes such as a wrong slot or a file type the core can't open are reported. To check it yourself, with a copy of [DiskFetch_MiSTer](https://github.com/danifunker/DiskFetch_MiSTer) beside this one, run `cargo run -p diskfetch-build -- db` there.

### Offering bigger sizes

Publish disks small, and let people choose more room:

```yaml
resize:
  partition: 3              # the one that grows, counted from 1; `rb-cli inspect` shows it under `slot`
  sizes: [100M, 500M]       # whole-disk sizes, each one booted on a MiSTer first
```

The partition has to be the last on the disk. For now it has to be a Mac HFS volume on a disk with an Apple partition map.

### NVRAM

An NVRAM file belongs to a machine, not to a disk, so:

- A disk for one kind of machine can bring its own, named like the disk.
- A disk for a group must not. Each core adds its own blank file, from `default_nvram` in its overlay.
- `nvram_sizes` in the overlay lists the sizes a core takes, the best first. Others are refused, and older ones reported.
- `needs_nvram: true` is for machines that don't start an installed system without it.

### Cores

If the core has no file in `overlays/` yet, add one with the slots from its `CONF_STR`. `remembered: true` is for slots that start with `SC`.

## License

This list is free software under the GNU General Public License, version 2 or, at your option, any later version. See [LICENSE](LICENSE). That covers the list and its descriptions, not the disks it links to, which belong to their own authors.
