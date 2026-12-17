---
hide:
  - toc
title: hotio/tautulli
---

[:octicons-mark-github-16: GitHub](https://github.com/hotio/tautulli){ class="header-links" target="_blank" rel="noopener" }  
[:octicons-container-16: ghcr.io](https://github.com/orgs/hotio/packages/container/package/tautulli){ class="header-links" target="_blank" rel="noopener" }  

[:octicons-link-16: Upstream Project](https://github.com/tautulli/tautulli){ class="header-links" target="_blank" rel="noopener" }  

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
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag1851" onclick="CopyToClipboard('tag1851');return false;" class="tag-decoration">release</div><div id="tag24328" onclick="CopyToClipboard('tag24328');return false;" class="tag-decoration">release-50ba018</div><div id="tag30306" onclick="CopyToClipboard('tag30306');return false;" class="tag-decoration">release-2.19.2</div><div id="tag15028" onclick="CopyToClipboard('tag15028');return false;" class="tag-decoration">release-v2</div><div id="tag18417" onclick="CopyToClipboard('tag18417');return false;" class="tag-decoration">release-v2.19</div><div id="tag19610" onclick="CopyToClipboard('tag19610');return false;" class="tag-decoration">release-v2.19.2</div></td><td>Releases</td><td><a href="https://github.com/hotio/tautulli/commit/50ba01851795c169f06666ba18034c8df830cb7b" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/tautulli/actions/runs/49948048167" target="_blank">2026-12-17 01:09:30</a></td></tr>
<tr><td><div id="tag13396" onclick="CopyToClipboard('tag13396');return false;" class="tag-decoration">testing</div><div id="tag27789" onclick="CopyToClipboard('tag27789');return false;" class="tag-decoration">testing-c34616c</div><div id="tag31554" onclick="CopyToClipboard('tag31554');return false;" class="tag-decoration">testing-2.19.2</div><div id="tag15870" onclick="CopyToClipboard('tag15870');return false;" class="tag-decoration">testing-v2</div><div id="tag28992" onclick="CopyToClipboard('tag28992');return false;" class="tag-decoration">testing-v2.19</div><div id="tag16343" onclick="CopyToClipboard('tag16343');return false;" class="tag-decoration">testing-v2.19.2</div></td><td>Pre-releases</td><td><a href="https://github.com/hotio/tautulli/commit/c34616cb1dbe9c796a80ed2929e9a4669b9de79d" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/tautulli/actions/runs/49948047514" target="_blank">2026-12-17 01:09:30</a></td></tr>
</tbody>
  </table>
</div>

## Starting the container

=== "cli"

    ```shell linenums="1"
    docker run --rm \
        --name="tautulli" \
        -p 8181:8181 \
        -e PUID=1000 \
        -e PGID=1000 \
        -e UMASK=002 \
        -e TZ="Etc/UTC" \
        -e WEBUI_PORTS="8181/tcp" \ #(3)!
        -v /<host_folder_config>:/config \
        ghcr.io/hotio/tautulli
    ```

    --8<-- "includes/annotations.md"

=== "compose"

    ```yaml linenums="1"
    services:
      tautulli:
        container_name: tautulli
        image: ghcr.io/hotio/tautulli
        ports:
          - "8181:8181"
        environment:
          - PUID=1000
          - PGID=1000
          - UMASK=002
          - TZ=Etc/UTC
          - WEBUI_PORTS=8181/tcp #(3)!
        volumes:
          - /<host_folder_config>:/config
    ```

    --8<-- "includes/annotations.md"

--8<-- "includes/wireguard.md"
