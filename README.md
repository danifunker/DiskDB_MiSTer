# DiskDB

The list of disks that [DiskFetch](https://github.com/danifunker/DiskFetch_MiSTer) offers on a MiSTer. It holds descriptions and links; the disks themselves are on archive.org.

| Path | What |
|---|---|
| `packages/` | One file per download |
| `groups.yaml` | Cores that can use the same disks |
| `overlays/` | What a core's own menu can't tell: default NVRAM, and which release to use |
| `cores.json` | Computer cores named on the MiSTer wiki; those not officially released yet are left out of `db.json` |
| `slots.json` | Each core's disk slots and options, read from the source of its newest release |
| `mgl/` | A launcher for each hard disk on each core |
| `db.json` | Built from the above; what the MiSTer reads |

`cores.json`, `slots.json`, `mgl/` and `db.json` are made by a job that runs every night and after each change. Don't edit them by hand.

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

### Launchers

Each hard disk gets an MGL file for each of its cores, and DiskFetch installs it with the disk. It starts the core with the disk's own settings, which begin as the core's defaults. To begin with others, name them as the core's menu shows them:

```yaml
options:
  MacLC: { Memory: 10 MB }
```

An option or value the released core doesn't have is refused. Package ids become the setup's name in Main, so keep them short.

### Cores

Only cores in MiSTer's official distribution are offered. You can add disks and overlays for one that is still waiting: they appear the night after it's released.

Slots are read from the core itself, so a new core usually needs nothing. Add a file to `overlays/` for:

- `default_nvram`, `nvram_sizes` and `needs_nvram`, as above
- `rbf`, when a core is released in several versions, such as `SunSparcStation20_55mhz`
- `slots`, to correct one that was read wrongly or listed as `unclear` in `slots.json`:

  ```yaml
  slots:
    disk0: { index: 0, kind: hdd, ext: [vhd], remembered: true }
  ```

## License

This list is free software under the GNU General Public License, version 2 or, at your option, any later version. See [LICENSE](LICENSE). That covers the list and its descriptions, not the disks it links to, which belong to their own authors.
