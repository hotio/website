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
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag17550" onclick="CopyToClipboard('tag17550');return false;" class="tag-decoration">release</div><div id="tag14654" onclick="CopyToClipboard('tag14654');return false;" class="tag-decoration">release-6e3f8d0</div><div id="tag12423" onclick="CopyToClipboard('tag12423');return false;" class="tag-decoration">release-9.5.0</div><div id="tag30648" onclick="CopyToClipboard('tag30648');return false;" class="tag-decoration">release-v9</div><div id="tag31452" onclick="CopyToClipboard('tag31452');return false;" class="tag-decoration">release-v9.5</div><div id="tag13133" onclick="CopyToClipboard('tag13133');return false;" class="tag-decoration">release-v9.5.0</div></td><td>Releases</td><td><a href="https://github.com/hotio/nzbhydra2/commit/6e3f8d0a5d93a230aa4471f5b8fc032f94ceed3e" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/nzbhydra2/actions/runs/49486877417" target="_blank">2026-12-15 07:18:57</a></td></tr>
<tr><td><div id="tag23031" onclick="CopyToClipboard('tag23031');return false;" class="tag-decoration">testing</div><div id="tag22016" onclick="CopyToClipboard('tag22016');return false;" class="tag-decoration">testing-3be2ee2</div><div id="tag19193" onclick="CopyToClipboard('tag19193');return false;" class="tag-decoration">testing-9.5.0</div><div id="tag21185" onclick="CopyToClipboard('tag21185');return false;" class="tag-decoration">testing-v9</div><div id="tag27321" onclick="CopyToClipboard('tag27321');return false;" class="tag-decoration">testing-v9.5</div><div id="tag15742" onclick="CopyToClipboard('tag15742');return false;" class="tag-decoration">testing-v9.5.0</div></td><td>Pre-releases</td><td><a href="https://github.com/hotio/nzbhydra2/commit/3be2ee2dac3a0a4cc85d17f438af7db6bbe5664a" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/nzbhydra2/actions/runs/49487234455" target="_blank">2026-12-15 07:21:20</a></td></tr>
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
