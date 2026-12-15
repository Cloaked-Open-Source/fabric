# The Fabric code log

`code-log.jsonl` lists every version of the code a Cloaked Fabric pod has been announced to run.
A Fabric pod is the attested server that holds one person's encrypted data. Before a Cloaked app
lends a person's key to a pod, it reads this file and refuses a pod whose code is not in it.

The apps read it at one fixed address:

    https://raw.githubusercontent.com/Cloaked-Open-Source/fabric/main/release/code-log.jsonl

## What a line holds

One JSON object a line, oldest first. Nothing in it is secret.

| Field | Meaning |
|---|---|
| `seq` | The line's number: 1, 2, 3, ... |
| `ts` | When the line was written (UTC). |
| `pool` | Which group of pods runs this code. |
| `pcr17` | The code version a pod's attestation reports: 96 hex characters. It is the hash of the pod's policy, which pins the image, its settings and its mounts. |
| `image` | The digest of the container image (`sha256:` and 64 hex characters). |
| `commit` | The source commit the image was built from. |
| `logs` | `locked`, or `readable` for a debug build that must never hold real data. |
| `env`, `rendered` | Only on a line for another environment's pods (for example `dev`): the environment, and the commit its pod settings were made from (not on lines 94 to 96, which are older). A line without `env` is the build cluster's own. |
| `dirty` | Only when the image was built from uncommitted changes: true. |
| `ci` | Only on newer lines: the digest the automated build made for the same commit, or `none`. A line without it was not compared. |
| `prev` | The `hash` of the line before (64 zeros on line 1). |
| `hash` | The SHA-256, in hex, of the line's own object without `hash`, written as JSON with sorted keys, no spaces (`,` and `:` alone) and every character outside ASCII as a `\uXXXX` escape. In Python: `json.dumps(body, sort_keys=True, separators=(",", ":"))`. |

## How to check it

1. Fetch the file over https. A file that cannot be read is a refusal, not a pass.
2. For each line in order: `seq` is the line's number, `prev` is the `hash` of the line before,
   and `hash` is as described above. A line that fails means the log was changed: stop.
3. Keep the last line you saw (`seq` and `hash`). The next file you fetch must still hold that
   line unchanged. A shorter file, or another hash at that `seq`, is a rewritten log: stop.
4. Look the pod's attested `pcr17` up among the lines of your own environment.

## How it gets here

An automated job in Cloaked's source repository writes this folder each time a line is added.
Lines are only ever added: the job refuses to publish a file that does not start with the bytes
already here, it refuses to start over if the file here goes missing, and it never force-pushes.
Nobody edits this folder by hand.

The job's commits are by the GitHub account `cloaked-fabric`. It signs each of them with an SSH
key it uses for nothing else, and checks the signature before it pushes. The key's public half:

    ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIDn4xlS7pAjwt3wjJwj83kEwpRqvv3gnlj7wFPXFWNi/

## What it does not show

The chain shows that no line was edited or dropped. It does not show who wrote a line: lines are
not signed yet. An app that remembers the last line it saw (step 3) notices a rewritten log; a
line added by someone who can write here would look like any other.

The signature on a commit shows that the job made that commit. It is not what an app trusts: an
app checks the chain of hashes in the file itself.
