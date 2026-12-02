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
<tr><td><div id="tag20042" onclick="CopyToClipboard('tag20042');return false;" class="tag-decoration">nightly</div><div id="tag18006" onclick="CopyToClipboard('tag18006');return false;" class="tag-decoration">nightly-dc813fc</div><div id="tag13041" onclick="CopyToClipboard('tag13041');return false;" class="tag-decoration">nightly-7.1.1.10996</div></td><td>nightly</td><td><a href="https://github.com/hotio/radarr/commit/dc813fc848830eb2c18c44d16ffbec3ecc84dfcd" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/radarr/actions/runs/46783980710" target="_blank">2026-12-02 01:02:35</a></td></tr>
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag22828" onclick="CopyToClipboard('tag22828');return false;" class="tag-decoration">release</div><div id="tag22870" onclick="CopyToClipboard('tag22870');return false;" class="tag-decoration">release-338e288</div><div id="tag28361" onclick="CopyToClipboard('tag28361');return false;" class="tag-decoration">release-7.0.3.10918</div></td><td>master</td><td><a href="https://github.com/hotio/radarr/commit/338e288c2b123ad527a76cce17185bdeae348ded" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/radarr/actions/runs/46090819730" target="_blank">2026-11-28 00:59:47</a></td></tr>
<tr><td><div id="tag29147" onclick="CopyToClipboard('tag29147');return false;" class="tag-decoration">testing</div><div id="tag20739" onclick="CopyToClipboard('tag20739');return false;" class="tag-decoration">testing-751d398</div><div id="tag1866" onclick="CopyToClipboard('tag1866');return false;" class="tag-decoration">testing-7.1.0.10948</div></td><td>develop</td><td><a href="https://github.com/hotio/radarr/commit/751d3983ecdfb960503cd3d6f0b50fc8e52bbba9" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/radarr/actions/runs/46090824131" target="_blank">2026-11-28 00:59:50</a></td></tr>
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
