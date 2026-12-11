---
hide:
  - toc
title: hotio/whisparr
---

[:octicons-mark-github-16: GitHub](https://github.com/hotio/whisparr){ class="header-links" target="_blank" rel="noopener" }  
[:octicons-container-16: ghcr.io](https://github.com/orgs/hotio/packages/container/package/whisparr){ class="header-links" target="_blank" rel="noopener" }  

[:octicons-link-16: Upstream Project v2](https://github.com/whisparr/whisparr){ class="header-links" target="_blank" rel="noopener" }  
[:octicons-link-16: Upstream Project v3](https://github.com/whisparr/whisparr-eros){ class="header-links" target="_blank" rel="noopener" }  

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
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag21295" onclick="CopyToClipboard('tag21295');return false;" class="tag-decoration">v2</div><div id="tag29432" onclick="CopyToClipboard('tag29432');return false;" class="tag-decoration">v2-8acb98a</div><div id="tag7291" onclick="CopyToClipboard('tag7291');return false;" class="tag-decoration">v2-2.3.0-release.455</div><div id="tag6272" onclick="CopyToClipboard('tag6272');return false;" class="tag-decoration">v2-v2</div><div id="tag31240" onclick="CopyToClipboard('tag31240');return false;" class="tag-decoration">v2-v2.3</div><div id="tag27598" onclick="CopyToClipboard('tag27598');return false;" class="tag-decoration">v2-v2.3.0</div></td><td>v2</td><td><a href="https://github.com/hotio/whisparr/commit/8acb98a3b394fb4befdea229ef99b5275aacd31f" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/whisparr/actions/runs/48424753702" target="_blank">2026-12-09 22:52:13</a></td></tr>
<tr><td><div id="tag14175" onclick="CopyToClipboard('tag14175');return false;" class="tag-decoration">v2-develop</div><div id="tag18528" onclick="CopyToClipboard('tag18528');return false;" class="tag-decoration">v2-develop-97baaf6</div><div id="tag19842" onclick="CopyToClipboard('tag19842');return false;" class="tag-decoration">v2-develop-2.3.0-develop.453</div><div id="tag23781" onclick="CopyToClipboard('tag23781');return false;" class="tag-decoration">v2-develop-v2</div><div id="tag30969" onclick="CopyToClipboard('tag30969');return false;" class="tag-decoration">v2-develop-v2.3</div><div id="tag17475" onclick="CopyToClipboard('tag17475');return false;" class="tag-decoration">v2-develop-v2.3.0</div></td><td>v2-develop</td><td><a href="https://github.com/hotio/whisparr/commit/97baaf651162f51582b91222f5560d9ea0e20f12" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/whisparr/actions/runs/48868942698" target="_blank">2026-12-11 20:27:09</a></td></tr>
<tr><td><div id="tag27533" onclick="CopyToClipboard('tag27533');return false;" class="tag-decoration">v3</div><div id="tag30870" onclick="CopyToClipboard('tag30870');return false;" class="tag-decoration">v3-f2c14e9</div><div id="tag5024" onclick="CopyToClipboard('tag5024');return false;" class="tag-decoration">v3-3.6.5-release.1886</div><div id="tag14089" onclick="CopyToClipboard('tag14089');return false;" class="tag-decoration">v3-v3</div><div id="tag2419" onclick="CopyToClipboard('tag2419');return false;" class="tag-decoration">v3-v3.6</div><div id="tag17501" onclick="CopyToClipboard('tag17501');return false;" class="tag-decoration">v3-v3.6.5</div></td><td>eros</td><td><a href="https://github.com/hotio/whisparr/commit/f2c14e9367feabee29537eb4929c58a28f7531d6" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/whisparr/actions/runs/48868963322" target="_blank">2026-12-11 20:27:16</a></td></tr>
<tr><td><div id="tag31071" onclick="CopyToClipboard('tag31071');return false;" class="tag-decoration">v3-develop</div><div id="tag210" onclick="CopyToClipboard('tag210');return false;" class="tag-decoration">v3-develop-060cca8</div><div id="tag20840" onclick="CopyToClipboard('tag20840');return false;" class="tag-decoration">v3-develop-3.6.6-develop.1954</div><div id="tag7144" onclick="CopyToClipboard('tag7144');return false;" class="tag-decoration">v3-develop-v3</div><div id="tag11726" onclick="CopyToClipboard('tag11726');return false;" class="tag-decoration">v3-develop-v3.6</div><div id="tag2147" onclick="CopyToClipboard('tag2147');return false;" class="tag-decoration">v3-develop-v3.6.6</div></td><td>eros-develop</td><td><a href="https://github.com/hotio/whisparr/commit/060cca8d18f3e53aefeef324971b3fd2d7c0768e" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/whisparr/actions/runs/48868938365" target="_blank">2026-12-11 20:27:08</a></td></tr>
</tbody>
  </table>
</div>

## Starting the container

=== "cli"

    ```shell linenums="1"
    docker run --rm \
        --name="whisparr" \
        -p 6969:6969 \
        -e PUID=1000 \
        -e PGID=1000 \
        -e UMASK=002 \
        -e TZ="Etc/UTC" \
        -e WEBUI_PORTS="6969/tcp" \ #(3)!
        -v /<host_folder_config>:/config \
        -v /<host_folder_data>:/data \
        ghcr.io/hotio/whisparr
    ```

    --8<-- "includes/annotations.md"

=== "compose"

    ```yaml linenums="1"
    services:
      whisparr:
        container_name: whisparr
        image: ghcr.io/hotio/whisparr
        ports:
          - "6969:6969"
        environment:
          - PUID=1000
          - PGID=1000
          - UMASK=002
          - TZ=Etc/UTC
          - WEBUI_PORTS=6969/tcp #(3)!
        volumes:
          - /<host_folder_config>:/config
          - /<host_folder_data>:/data
    ```

    --8<-- "includes/annotations.md"

--8<-- "includes/wireguard.md"
