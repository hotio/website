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
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag24015" onclick="CopyToClipboard('tag24015');return false;" class="tag-decoration">release</div><div id="tag9801" onclick="CopyToClipboard('tag9801');return false;" class="tag-decoration">release-462b491</div><div id="tag4771" onclick="CopyToClipboard('tag4771');return false;" class="tag-decoration">release-2.19.2</div><div id="tag16531" onclick="CopyToClipboard('tag16531');return false;" class="tag-decoration">release-v2</div><div id="tag12474" onclick="CopyToClipboard('tag12474');return false;" class="tag-decoration">release-v2.19</div><div id="tag13010" onclick="CopyToClipboard('tag13010');return false;" class="tag-decoration">release-v2.19.2</div></td><td>Releases</td><td><a href="https://github.com/hotio/tautulli/commit/462b491adfb65352fd675b046c7aca20396b1f78" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/tautulli/actions/runs/53125047881" target="_blank">2027-01-01 10:22:17</a></td></tr>
<tr><td><div id="tag2201" onclick="CopyToClipboard('tag2201');return false;" class="tag-decoration">testing</div><div id="tag27181" onclick="CopyToClipboard('tag27181');return false;" class="tag-decoration">testing-e00154f</div><div id="tag3739" onclick="CopyToClipboard('tag3739');return false;" class="tag-decoration">testing-2.19.2</div><div id="tag10556" onclick="CopyToClipboard('tag10556');return false;" class="tag-decoration">testing-v2</div><div id="tag1025" onclick="CopyToClipboard('tag1025');return false;" class="tag-decoration">testing-v2.19</div><div id="tag25229" onclick="CopyToClipboard('tag25229');return false;" class="tag-decoration">testing-v2.19.2</div></td><td>Pre-releases</td><td><a href="https://github.com/hotio/tautulli/commit/e00154f69b67af17392b0842a713929b951e3f8c" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/tautulli/actions/runs/53125063031" target="_blank">2027-01-01 10:22:25</a></td></tr>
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
