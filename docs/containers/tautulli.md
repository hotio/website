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
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag12779" onclick="CopyToClipboard('tag12779');return false;" class="tag-decoration">release</div><div id="tag9615" onclick="CopyToClipboard('tag9615');return false;" class="tag-decoration">release-8225541</div><div id="tag24287" onclick="CopyToClipboard('tag24287');return false;" class="tag-decoration">release-2.19.2</div><div id="tag21475" onclick="CopyToClipboard('tag21475');return false;" class="tag-decoration">release-v2</div><div id="tag27869" onclick="CopyToClipboard('tag27869');return false;" class="tag-decoration">release-v2.19</div><div id="tag5632" onclick="CopyToClipboard('tag5632');return false;" class="tag-decoration">release-v2.19.2</div></td><td>Releases</td><td><a href="https://github.com/hotio/tautulli/commit/8225541db85e469d3e3ccdbcd9f02442c02fe6c2" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/tautulli/actions/runs/48022526801" target="_blank">2026-12-08 08:44:51</a></td></tr>
<tr><td><div id="tag23819" onclick="CopyToClipboard('tag23819');return false;" class="tag-decoration">testing</div><div id="tag20392" onclick="CopyToClipboard('tag20392');return false;" class="tag-decoration">testing-8e59b65</div><div id="tag16696" onclick="CopyToClipboard('tag16696');return false;" class="tag-decoration">testing-2.19.2</div><div id="tag1357" onclick="CopyToClipboard('tag1357');return false;" class="tag-decoration">testing-v2</div><div id="tag14841" onclick="CopyToClipboard('tag14841');return false;" class="tag-decoration">testing-v2.19</div><div id="tag23729" onclick="CopyToClipboard('tag23729');return false;" class="tag-decoration">testing-v2.19.2</div></td><td>Pre-releases</td><td><a href="https://github.com/hotio/tautulli/commit/8e59b65c29a61afcda2a3d40b53c6193bf542bfe" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/tautulli/actions/runs/48022528181" target="_blank">2026-12-08 08:44:51</a></td></tr>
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
