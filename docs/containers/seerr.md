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
<tr><td><div id="tag29516" onclick="CopyToClipboard('tag29516');return false;" class="tag-decoration">nightly</div><div id="tag15734" onclick="CopyToClipboard('tag15734');return false;" class="tag-decoration">nightly-6928e4e</div><div id="tag16774" onclick="CopyToClipboard('tag16774');return false;" class="tag-decoration">nightly-66153957142510de2e3a79012322ae67f95c824a</div></td><td>Every commit to develop</td><td><a href="https://github.com/hotio/seerr/commit/6928e4e9d95b5d1fd92c5d818d87401f567b1482" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/seerr/actions/runs/50226728898" target="_blank">2026-12-18 04:42:56</a></td></tr>
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag23501" onclick="CopyToClipboard('tag23501');return false;" class="tag-decoration">release</div><div id="tag9078" onclick="CopyToClipboard('tag9078');return false;" class="tag-decoration">release-3457e1a</div><div id="tag10370" onclick="CopyToClipboard('tag10370');return false;" class="tag-decoration">release-3.5.2</div><div id="tag30842" onclick="CopyToClipboard('tag30842');return false;" class="tag-decoration">release-v3</div><div id="tag11530" onclick="CopyToClipboard('tag11530');return false;" class="tag-decoration">release-v3.5</div><div id="tag11230" onclick="CopyToClipboard('tag11230');return false;" class="tag-decoration">release-v3.5.2</div></td><td>Releases</td><td><a href="https://github.com/hotio/seerr/commit/3457e1af1725e7c27e9f5a1a21007ff882ba0a83" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/seerr/actions/runs/50226730190" target="_blank">2026-12-18 04:42:57</a></td></tr>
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
