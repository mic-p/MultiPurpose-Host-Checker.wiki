## Check if there is enough restic snapshots in the time period specified.
_restic_snapshots_ check can load all the information needed by restic from
- configuration option, but only for S3 repo
- the text file _restic_envs_file_ where variables is read and exported to restic env command. The text syntax is: VARIABLE = value
<br>

Configuration check option:
- Check name: restic_snapshots
- Mandatory options: 
  - restic_envs_file, **or**
  - restic_repo
  - restic_pwd
  - access_key
  - secret_key
- Optional options:
  - min_snapshots, default: 1
  - snapshots_period, default: 2d
  - restic_exe, default: restic (call from path)
  - restic_tags, default: None
- Special configuration:
  - None



