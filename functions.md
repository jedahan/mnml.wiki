Place your favorite functions here! Feel free to make pull requests.

### mnml_time
Shows the time. Refreshed the prompt every 15 seconds.

```zsh
mnml_clock() { date -u +"[%H:%M]" }   # render the time
TMOUT=15; TRAPALRM() { mnml::prompt } # rerender the prompt every 15 seconds
```