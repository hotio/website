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
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag14916" onclick="CopyToClipboard('tag14916');return false;" class="tag-decoration">release</div><div id="tag24585" onclick="CopyToClipboard('tag24585');return false;" class="tag-decoration">release-c3fb262</div><div id="tag15663" onclick="CopyToClipboard('tag15663');return false;" class="tag-decoration">release-2.19.1</div><div id="tag29097" onclick="CopyToClipboard('tag29097');return false;" class="tag-decoration">release-v2</div><div id="tag5880" onclick="CopyToClipboard('tag5880');return false;" class="tag-decoration">release-v2.19</div><div id="tag14407" onclick="CopyToClipboard('tag14407');return false;" class="tag-decoration">release-v2.19.1</div></td><td>Releases</td><td><a href="https://github.com/hotio/tautulli/commit/c3fb262555ecffc696b0024425e3af08e2e5fb4e" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/tautulli/actions/runs/47568460638" target="_blank">2026-12-05 20:58:12</a></td></tr>
<tr><td><div id="tag29751" onclick="CopyToClipboard('tag29751');return false;" class="tag-decoration">testing</div><div id="tag21759" onclick="CopyToClipboard('tag21759');return false;" class="tag-decoration">testing-4fdd9bd</div><div id="tag3601" onclick="CopyToClipboard('tag3601');return false;" class="tag-decoration">testing-2.19.1</div><div id="tag28272" onclick="CopyToClipboard('tag28272');return false;" class="tag-decoration">testing-v2</div><div id="tag22791" onclick="CopyToClipboard('tag22791');return false;" class="tag-decoration">testing-v2.19</div><div id="tag30433" onclick="CopyToClipboard('tag30433');return false;" class="tag-decoration">testing-v2.19.1</div></td><td>Pre-releases</td><td><a href="https://github.com/hotio/tautulli/commit/4fdd9bd532d902d9a83866ce96234269b5f9400f" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/tautulli/actions/runs/47568461553" target="_blank">2026-12-05 20:58:13</a></td></tr>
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
