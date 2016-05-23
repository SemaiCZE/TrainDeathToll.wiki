# Task queue message format

New tweets are parsed by `read_tweets.py` script and send to task queue **new-tweets**. This is Google AppEngine PULL queue (defined in `queue.yaml` file). Messages are in json format with utf-8 strings.

## Tags

GAE PULL queue supports tags, so our messages are tagged by `START` or `END` tag.

- `START` - messages with the beggining of a new issue
- `END` - messages with the end of an issue

## Format

Messages are in following json format:

```{.json}
{
    "publish_time": 1463988850,
    "track_number": "170",
    "description": "Beroun - Plzeň - Cheb v úseku D.Žandov - Lipová u Chebu",
    "cause": "Závada tratě",
    "desired_end": "11:20",
    "link": "https://t.co/552pgDNC5x"
}
```

- _publish_time_ - unix timestamp of tweet creation
- _track_number_ - number of track where the issue occurs (3-digit number)
- _description_ - human readable description of track and more detailed place of issue
- _cause_ - cause of the issue (like broken train, broken track, ...). `END` messages have "Mimořádnost ukončena" string here.
- _desired_end_ - info when probably will be the issue fixed (only for `START` messages, not sure if it's mandatory)
- _link_ - hyperlink to CD website pointing to the same issue