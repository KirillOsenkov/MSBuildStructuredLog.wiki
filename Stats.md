http://www.somsubhra.com/github-release-stats/?username=KirillOsenkov&repository=MSBuildStructuredLog

https://api.github.com/repos/KirillOsenkov/MSBuildStructuredLog/releases

`cat releases.json | jq '.[] | .assets[] | select(.name | endswith(".nupkg")) | .download_count' | sort -n`