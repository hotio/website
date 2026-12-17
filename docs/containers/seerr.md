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
<tr><td><div id="tag9481" onclick="CopyToClipboard('tag9481');return false;" class="tag-decoration">nightly</div><div id="tag21082" onclick="CopyToClipboard('tag21082');return false;" class="tag-decoration">nightly-920f370</div><div id="tag13447" onclick="CopyToClipboard('tag13447');return false;" class="tag-decoration">nightly-62f45d2b1fd4b697697d2b0af81c4d9f548fad6d</div></td><td>Every commit to develop</td><td><a href="https://github.com/hotio/seerr/commit/920f37058f655d77481d1ad0c87cab56d14a2fff" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/seerr/actions/runs/49944834545" target="_blank">2026-12-17 00:48:39</a></td></tr>
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag27986" onclick="CopyToClipboard('tag27986');return false;" class="tag-decoration">release</div><div id="tag27231" onclick="CopyToClipboard('tag27231');return false;" class="tag-decoration">release-dba3564</div><div id="tag674" onclick="CopyToClipboard('tag674');return false;" class="tag-decoration">release-3.5.2</div><div id="tag4780" onclick="CopyToClipboard('tag4780');return false;" class="tag-decoration">release-v3</div><div id="tag4749" onclick="CopyToClipboard('tag4749');return false;" class="tag-decoration">release-v3.5</div><div id="tag19511" onclick="CopyToClipboard('tag19511');return false;" class="tag-decoration">release-v3.5.2</div></td><td>Releases</td><td><a href="https://github.com/hotio/seerr/commit/dba35645ae9972a47bc8c579572276013f036fb1" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/seerr/actions/runs/49944852363" target="_blank">2026-12-17 00:48:45</a></td></tr>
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
