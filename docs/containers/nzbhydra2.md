---
hide:
  - toc
title: hotio/nzbhydra2
---

[:octicons-mark-github-16: GitHub](https://github.com/hotio/nzbhydra2){ class="header-links" target="_blank" rel="noopener" }  
[:octicons-container-16: ghcr.io](https://github.com/orgs/hotio/packages/container/package/nzbhydra2){ class="header-links" target="_blank" rel="noopener" }  

[:octicons-link-16: Upstream Project](https://github.com/theotherp/nzbhydra2){ class="header-links" target="_blank" rel="noopener" }  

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
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag26901" onclick="CopyToClipboard('tag26901');return false;" class="tag-decoration">release</div><div id="tag23008" onclick="CopyToClipboard('tag23008');return false;" class="tag-decoration">release-3d4ffa8</div><div id="tag31697" onclick="CopyToClipboard('tag31697');return false;" class="tag-decoration">release-9.6.0</div><div id="tag27423" onclick="CopyToClipboard('tag27423');return false;" class="tag-decoration">release-v9</div><div id="tag22729" onclick="CopyToClipboard('tag22729');return false;" class="tag-decoration">release-v9.6</div><div id="tag1253" onclick="CopyToClipboard('tag1253');return false;" class="tag-decoration">release-v9.6.0</div></td><td>Releases</td><td><a href="https://github.com/hotio/nzbhydra2/commit/3d4ffa8f7e609528c85b5d0b05174da1176f5cf6" target="_blank">update to Ubuntu 26.04</a></td><td><a href="https://github.com/hotio/nzbhydra2/actions/runs/51904087829" target="_blank">2026-12-26 05:38:35</a></td></tr>
<tr><td><div id="tag12433" onclick="CopyToClipboard('tag12433');return false;" class="tag-decoration">testing</div><div id="tag21615" onclick="CopyToClipboard('tag21615');return false;" class="tag-decoration">testing-67c7370</div><div id="tag20809" onclick="CopyToClipboard('tag20809');return false;" class="tag-decoration">testing-9.6.0</div><div id="tag15743" onclick="CopyToClipboard('tag15743');return false;" class="tag-decoration">testing-v9</div><div id="tag8164" onclick="CopyToClipboard('tag8164');return false;" class="tag-decoration">testing-v9.6</div><div id="tag31442" onclick="CopyToClipboard('tag31442');return false;" class="tag-decoration">testing-v9.6.0</div></td><td>Pre-releases</td><td><a href="https://github.com/hotio/nzbhydra2/commit/67c7370ac7faf28f1afbbb6d97e2ab78b51b5211" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/nzbhydra2/actions/runs/51678557275" target="_blank">2026-12-24 22:29:29</a></td></tr>
</tbody>
  </table>
</div>

## Starting the container

=== "cli"

    ```shell linenums="1"
    docker run --rm \
        --name="nzbhydra2" \
        -p 5076:5076 \
        -e PUID=1000 \
        -e PGID=1000 \
        -e UMASK=002 \
        -e TZ="Etc/UTC" \
        -e WEBUI_PORTS="5076/tcp" \ #(3)!
        -v /<host_folder_config>:/config \
        ghcr.io/hotio/nzbhydra2
    ```

    --8<-- "includes/annotations.md"

=== "compose"

    ```yaml linenums="1"
    services:
      nzbhydra2:
        container_name: nzbhydra2
        image: ghcr.io/hotio/nzbhydra2
        ports:
          - "5076:5076"
        environment:
          - PUID=1000
          - PGID=1000
          - UMASK=002
          - TZ=Etc/UTC
          - WEBUI_PORTS=5076/tcp #(3)!
        volumes:
          - /<host_folder_config>:/config
    ```

    --8<-- "includes/annotations.md"

--8<-- "includes/wireguard.md"
