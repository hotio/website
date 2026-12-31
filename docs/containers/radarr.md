---
hide:
  - toc
title: hotio/radarr
---

[:octicons-mark-github-16: GitHub](https://github.com/hotio/radarr){ class="header-links" target="_blank" rel="noopener" }  
[:octicons-container-16: ghcr.io](https://github.com/orgs/hotio/packages/container/package/radarr){ class="header-links" target="_blank" rel="noopener" }  

[:octicons-link-16: Upstream Project](https://github.com/radarr/radarr){ class="header-links" target="_blank" rel="noopener" }  

<div id="tags-table">
  <table>
    <thead>
      <tr>
        <th>Tags <span class="twemoji" title="Click Tag to Copy"><svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24"><path d="M11 9h2V7h-2m1 13c-4.41 0-8-3.59-8-8s3.59-8 8-8 8 3.59 8 8-3.59 8-8 8m0-18A10 10 0 0 0 2 12a10 10 0 0 0 10 10 10 10 0 0 0 10-10A10 10 0 0 0 12 2m-1 15h2v-6h-2z"></path></svg></span></th>
        <th>Description</th>
        <th>Commit</th>
        <th>Last Updated</th>
      </tr>
    </thead>
    <tbody id="tags-table-body">
<tr><td><div id="tag31986" onclick="CopyToClipboard('tag31986');return false;" class="tag-decoration">nightly</div><div id="tag22483" onclick="CopyToClipboard('tag22483');return false;" class="tag-decoration">nightly-0df6555</div><div id="tag24827" onclick="CopyToClipboard('tag24827');return false;" class="tag-decoration">nightly-7.2.1.11186</div></td><td>nightly</td><td><a href="https://github.com/hotio/radarr/commit/0df65551f55a364e0b334af02739f50bd378ea57" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/radarr/actions/runs/53025310920" target="_blank">2026-12-31 19:27:29</a></td></tr>
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag13213" onclick="CopyToClipboard('tag13213');return false;" class="tag-decoration">release</div><div id="tag26629" onclick="CopyToClipboard('tag26629');return false;" class="tag-decoration">release-c99c8ec</div><div id="tag10699" onclick="CopyToClipboard('tag10699');return false;" class="tag-decoration">release-7.1.2.11103</div></td><td>master</td><td><a href="https://github.com/hotio/radarr/commit/c99c8ecef32ad649405c6a10068943a0bfe19d59" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/radarr/actions/runs/52854804858" target="_blank">2026-12-30 22:39:15</a></td></tr>
<tr><td><div id="tag19058" onclick="CopyToClipboard('tag19058');return false;" class="tag-decoration">testing</div><div id="tag32151" onclick="CopyToClipboard('tag32151');return false;" class="tag-decoration">testing-e490d92</div><div id="tag32667" onclick="CopyToClipboard('tag32667');return false;" class="tag-decoration">testing-7.2.0.11156</div></td><td>develop</td><td><a href="https://github.com/hotio/radarr/commit/e490d924d81f860876e07dfe9b79a79cbb5cf667" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/radarr/actions/runs/52854811843" target="_blank">2026-12-30 22:39:18</a></td></tr>
</tbody>
  </table>
</div>

## Starting the container

=== "cli"

    ```shell linenums="1"
    docker run --rm \
        --name="radarr" \
        -p 7878:7878 \
        -e PUID=1000 \
        -e PGID=1000 \
        -e UMASK=002 \
        -e TZ="Etc/UTC" \
        -e WEBUI_PORTS="7878/tcp" \ #(3)!
        -v /<host_folder_config>:/config \
        -v /<host_folder_data>:/data \
        ghcr.io/hotio/radarr
    ```

    --8<-- "includes/annotations.md"

=== "compose"

    ```yaml linenums="1"
    services:
      radarr:
        container_name: radarr
        image: ghcr.io/hotio/radarr
        ports:
          - "7878:7878"
        environment:
          - PUID=1000
          - PGID=1000
          - UMASK=002
          - TZ=Etc/UTC
          - WEBUI_PORTS=7878/tcp #(3)!
        volumes:
          - /<host_folder_config>:/config
          - /<host_folder_data>:/data
    ```

    --8<-- "includes/annotations.md"

--8<-- "includes/wireguard.md"
