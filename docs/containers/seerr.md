---
hide:
  - toc
title: hotio/seerr
---

[:octicons-mark-github-16: GitHub](https://github.com/hotio/seerr){ class="header-links" target="_blank" rel="noopener" }  
[:octicons-container-16: ghcr.io](https://github.com/orgs/hotio/packages/container/package/seerr){ class="header-links" target="_blank" rel="noopener" }  

[:octicons-link-16: Upstream Project](https://github.com/seerr-team/seerr){ class="header-links" target="_blank" rel="noopener" }  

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
<tr><td><div id="tag9266" onclick="CopyToClipboard('tag9266');return false;" class="tag-decoration">nightly</div><div id="tag9815" onclick="CopyToClipboard('tag9815');return false;" class="tag-decoration">nightly-d2d4218</div><div id="tag10133" onclick="CopyToClipboard('tag10133');return false;" class="tag-decoration">nightly-262787e4210189d66b8a7a5bd10d93c0bb9a7cd1</div></td><td>Every commit to develop</td><td><a href="https://github.com/hotio/seerr/commit/d2d42188724cb859457acd61250ba8dbd2fdae82" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/seerr/actions/runs/52418084371" target="_blank">2026-12-29 00:35:14</a></td></tr>
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag20873" onclick="CopyToClipboard('tag20873');return false;" class="tag-decoration">release</div><div id="tag299" onclick="CopyToClipboard('tag299');return false;" class="tag-decoration">release-a768d37</div><div id="tag21836" onclick="CopyToClipboard('tag21836');return false;" class="tag-decoration">release-3.5.2</div><div id="tag11332" onclick="CopyToClipboard('tag11332');return false;" class="tag-decoration">release-v3</div><div id="tag14097" onclick="CopyToClipboard('tag14097');return false;" class="tag-decoration">release-v3.5</div><div id="tag513" onclick="CopyToClipboard('tag513');return false;" class="tag-decoration">release-v3.5.2</div></td><td>Releases</td><td><a href="https://github.com/hotio/seerr/commit/a768d3731e30c0360172f8a81f2b9f884adf97e4" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/seerr/actions/runs/51929049931" target="_blank">2026-12-26 09:35:36</a></td></tr>
</tbody>
  </table>
</div>

## Starting the container

=== "cli"

    ```shell linenums="1"
    docker run --rm \
        --name="seerr" \
        -p 5055:5055 \
        -e PUID=1000 \
        -e PGID=1000 \
        -e UMASK=002 \
        -e TZ="Etc/UTC" \
        -e WEBUI_PORTS="5055/tcp" \ #(3)!
        -v /<host_folder_config>:/config \
        ghcr.io/hotio/seerr
    ```

    --8<-- "includes/annotations.md"

=== "compose"

    ```yaml linenums="1"
    services:
      seerr:
        container_name: seerr
        image: ghcr.io/hotio/seerr
        ports:
          - "5055:5055"
        environment:
          - PUID=1000
          - PGID=1000
          - UMASK=002
          - TZ=Etc/UTC
          - WEBUI_PORTS=5055/tcp #(3)!
        volumes:
          - /<host_folder_config>:/config
    ```

    --8<-- "includes/annotations.md"

--8<-- "includes/wireguard.md"
