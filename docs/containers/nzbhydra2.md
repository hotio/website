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
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag20029" onclick="CopyToClipboard('tag20029');return false;" class="tag-decoration">release</div><div id="tag19972" onclick="CopyToClipboard('tag19972');return false;" class="tag-decoration">release-19d8f0e</div><div id="tag8902" onclick="CopyToClipboard('tag8902');return false;" class="tag-decoration">release-9.6.0</div><div id="tag17148" onclick="CopyToClipboard('tag17148');return false;" class="tag-decoration">release-v9</div><div id="tag18812" onclick="CopyToClipboard('tag18812');return false;" class="tag-decoration">release-v9.6</div><div id="tag20719" onclick="CopyToClipboard('tag20719');return false;" class="tag-decoration">release-v9.6.0</div></td><td>Releases</td><td><a href="https://github.com/hotio/nzbhydra2/commit/19d8f0e85b35106e86e8c82b6af9519f23c87411" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/nzbhydra2/actions/runs/50848221674" target="_blank">2026-12-21 16:37:58</a></td></tr>
<tr><td><div id="tag7548" onclick="CopyToClipboard('tag7548');return false;" class="tag-decoration">testing</div><div id="tag4494" onclick="CopyToClipboard('tag4494');return false;" class="tag-decoration">testing-c0c0a4a</div><div id="tag8754" onclick="CopyToClipboard('tag8754');return false;" class="tag-decoration">testing-9.6.0</div><div id="tag18747" onclick="CopyToClipboard('tag18747');return false;" class="tag-decoration">testing-v9</div><div id="tag13699" onclick="CopyToClipboard('tag13699');return false;" class="tag-decoration">testing-v9.6</div><div id="tag10359" onclick="CopyToClipboard('tag10359');return false;" class="tag-decoration">testing-v9.6.0</div></td><td>Pre-releases</td><td><a href="https://github.com/hotio/nzbhydra2/commit/c0c0a4a0b78a24b902866b3de58c1369beb8bb32" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/nzbhydra2/actions/runs/51559511859" target="_blank">2026-12-24 09:51:11</a></td></tr>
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
