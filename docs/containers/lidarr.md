---
hide:
  - toc
title: hotio/lidarr
---

[:octicons-mark-github-16: GitHub](https://github.com/hotio/lidarr){ class="header-links" target="_blank" rel="noopener" }  
[:octicons-container-16: ghcr.io](https://github.com/orgs/hotio/packages/container/package/lidarr){ class="header-links" target="_blank" rel="noopener" }  

[:octicons-link-16: Upstream Project](https://github.com/lidarr/lidarr){ class="header-links" target="_blank" rel="noopener" }  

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
<tr><td><div id="tag19398" onclick="CopyToClipboard('tag19398');return false;" class="tag-decoration">nightly</div><div id="tag14725" onclick="CopyToClipboard('tag14725');return false;" class="tag-decoration">nightly-4f0763e</div><div id="tag2510" onclick="CopyToClipboard('tag2510');return false;" class="tag-decoration">nightly-4.0.0.5260</div></td><td>nightly</td><td><a href="https://github.com/hotio/lidarr/commit/4f0763e00a0940e2b6e97f8b2061bb625a2c48b4" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/lidarr/actions/runs/46843383010" target="_blank">2026-12-02 08:39:53</a></td></tr>
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag27282" onclick="CopyToClipboard('tag27282');return false;" class="tag-decoration">release</div><div id="tag13005" onclick="CopyToClipboard('tag13005');return false;" class="tag-decoration">release-45dec73</div><div id="tag26343" onclick="CopyToClipboard('tag26343');return false;" class="tag-decoration">release-3.1.6.5079</div></td><td>master</td><td><a href="https://github.com/hotio/lidarr/commit/45dec73a47b858b333da1c6999ededc15e640683" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/lidarr/actions/runs/47093485021" target="_blank">2026-12-03 11:11:22</a></td></tr>
<tr><td><div id="tag17517" onclick="CopyToClipboard('tag17517');return false;" class="tag-decoration">testing</div><div id="tag15284" onclick="CopyToClipboard('tag15284');return false;" class="tag-decoration">testing-5fd6f6c</div><div id="tag21659" onclick="CopyToClipboard('tag21659');return false;" class="tag-decoration">testing-3.2.1.5196</div></td><td>develop</td><td><a href="https://github.com/hotio/lidarr/commit/5fd6f6c52f0409fa00dd842fa860b8c2f453d58c" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/lidarr/actions/runs/47093478652" target="_blank">2026-12-03 11:11:19</a></td></tr>
</tbody>
  </table>
</div>

## Starting the container

=== "cli"

    ```shell linenums="1"
    docker run --rm \
        --name="lidarr" \
        -p 8686:8686 \
        -e PUID=1000 \
        -e PGID=1000 \
        -e UMASK=002 \
        -e TZ="Etc/UTC" \
        -e WEBUI_PORTS="8686/tcp" \ #(3)!
        -v /<host_folder_config>:/config \
        -v /<host_folder_data>:/data \
        ghcr.io/hotio/lidarr
    ```

    --8<-- "includes/annotations.md"

=== "compose"

    ```yaml linenums="1"
    services:
      lidarr:
        container_name: lidarr
        image: ghcr.io/hotio/lidarr
        ports:
          - "8686:8686"
        environment:
          - PUID=1000
          - PGID=1000
          - UMASK=002
          - TZ=Etc/UTC
          - WEBUI_PORTS=8686/tcp #(3)!
        volumes:
          - /<host_folder_config>:/config
          - /<host_folder_data>:/data
    ```

    --8<-- "includes/annotations.md"

--8<-- "includes/wireguard.md"
