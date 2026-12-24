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
<tr><td><div id="tag19604" onclick="CopyToClipboard('tag19604');return false;" class="tag-decoration">nightly</div><div id="tag7548" onclick="CopyToClipboard('tag7548');return false;" class="tag-decoration">nightly-54934f2</div><div id="tag16162" onclick="CopyToClipboard('tag16162');return false;" class="tag-decoration">nightly-7.2.0.11120</div></td><td>nightly</td><td><a href="https://github.com/hotio/radarr/commit/54934f2718b8cd9c0d746481e3db55c20b665e33" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/radarr/actions/runs/51621135691" target="_blank">2026-12-24 16:05:52</a></td></tr>
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag12218" onclick="CopyToClipboard('tag12218');return false;" class="tag-decoration">release</div><div id="tag23438" onclick="CopyToClipboard('tag23438');return false;" class="tag-decoration">release-ec7a227</div><div id="tag23375" onclick="CopyToClipboard('tag23375');return false;" class="tag-decoration">release-7.1.2.11103</div></td><td>master</td><td><a href="https://github.com/hotio/radarr/commit/ec7a2278510e9e905cf4856d34df572830f7f40e" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/radarr/actions/runs/51479235356" target="_blank">2026-12-24 01:06:17</a></td></tr>
<tr><td><div id="tag1379" onclick="CopyToClipboard('tag1379');return false;" class="tag-decoration">testing</div><div id="tag10991" onclick="CopyToClipboard('tag10991');return false;" class="tag-decoration">testing-c33d898</div><div id="tag21322" onclick="CopyToClipboard('tag21322');return false;" class="tag-decoration">testing-7.1.2.11103</div></td><td>develop</td><td><a href="https://github.com/hotio/radarr/commit/c33d898b053f6d911086cedcdae2fe1a65e51c6f" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/radarr/actions/runs/51672900989" target="_blank">2026-12-24 21:48:23</a></td></tr>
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
