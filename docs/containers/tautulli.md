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
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag6214" onclick="CopyToClipboard('tag6214');return false;" class="tag-decoration">release</div><div id="tag11275" onclick="CopyToClipboard('tag11275');return false;" class="tag-decoration">release-c3fb262</div><div id="tag14409" onclick="CopyToClipboard('tag14409');return false;" class="tag-decoration">release-2.19.1</div><div id="tag10378" onclick="CopyToClipboard('tag10378');return false;" class="tag-decoration">release-v2</div><div id="tag16607" onclick="CopyToClipboard('tag16607');return false;" class="tag-decoration">release-v2.19</div><div id="tag6715" onclick="CopyToClipboard('tag6715');return false;" class="tag-decoration">release-v2.19.1</div></td><td>Releases</td><td><a href="https://github.com/hotio/tautulli/commit/c3fb262555ecffc696b0024425e3af08e2e5fb4e" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/tautulli/actions/runs/47568460638" target="_blank">2026-12-05 20:58:12</a></td></tr>
<tr><td><div id="tag25930" onclick="CopyToClipboard('tag25930');return false;" class="tag-decoration">testing</div><div id="tag17729" onclick="CopyToClipboard('tag17729');return false;" class="tag-decoration">testing-bc13005</div><div id="tag10096" onclick="CopyToClipboard('tag10096');return false;" class="tag-decoration">testing-2.19.1</div><div id="tag29751" onclick="CopyToClipboard('tag29751');return false;" class="tag-decoration">testing-v2</div><div id="tag22573" onclick="CopyToClipboard('tag22573');return false;" class="tag-decoration">testing-v2.19</div><div id="tag6493" onclick="CopyToClipboard('tag6493');return false;" class="tag-decoration">testing-v2.19.1</div></td><td>Pre-releases</td><td><a href="https://github.com/hotio/tautulli/commit/bc1300549ebe0197ec95cb577e0b3a314a7fced1" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/tautulli/actions/runs/47044560341" target="_blank">2026-12-03 05:42:35</a></td></tr>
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
