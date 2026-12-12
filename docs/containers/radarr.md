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
<tr><td><div id="tag24644" onclick="CopyToClipboard('tag24644');return false;" class="tag-decoration">nightly</div><div id="tag26779" onclick="CopyToClipboard('tag26779');return false;" class="tag-decoration">nightly-40806e0</div><div id="tag11131" onclick="CopyToClipboard('tag11131');return false;" class="tag-decoration">nightly-7.1.2.11046</div></td><td>nightly</td><td><a href="https://github.com/hotio/radarr/commit/40806e07adfdf7fbb790f79d82f9dbba387f114b" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/radarr/actions/runs/48426329740" target="_blank">2026-12-09 23:01:35</a></td></tr>
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag1949" onclick="CopyToClipboard('tag1949');return false;" class="tag-decoration">release</div><div id="tag14996" onclick="CopyToClipboard('tag14996');return false;" class="tag-decoration">release-401f7b7</div><div id="tag17339" onclick="CopyToClipboard('tag17339');return false;" class="tag-decoration">release-7.0.3.10918</div></td><td>master</td><td><a href="https://github.com/hotio/radarr/commit/401f7b719b2a0250d37d5e4cb62942c6cbada86d" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/radarr/actions/runs/48426350802" target="_blank">2026-12-09 23:01:43</a></td></tr>
<tr><td><div id="tag30727" onclick="CopyToClipboard('tag30727');return false;" class="tag-decoration">testing</div><div id="tag10334" onclick="CopyToClipboard('tag10334');return false;" class="tag-decoration">testing-1daeaf8</div><div id="tag12884" onclick="CopyToClipboard('tag12884');return false;" class="tag-decoration">testing-7.1.0.10948</div></td><td>develop</td><td><a href="https://github.com/hotio/radarr/commit/1daeaf81e70229b93c26957ebcae99f3ed1e0db5" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/radarr/actions/runs/48903304433" target="_blank">2026-12-12 00:06:59</a></td></tr>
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
