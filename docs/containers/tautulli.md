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
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag18858" onclick="CopyToClipboard('tag18858');return false;" class="tag-decoration">release</div><div id="tag87" onclick="CopyToClipboard('tag87');return false;" class="tag-decoration">release-7001ae4</div><div id="tag2322" onclick="CopyToClipboard('tag2322');return false;" class="tag-decoration">release-2.19.2</div><div id="tag22338" onclick="CopyToClipboard('tag22338');return false;" class="tag-decoration">release-v2</div><div id="tag17595" onclick="CopyToClipboard('tag17595');return false;" class="tag-decoration">release-v2.19</div><div id="tag31576" onclick="CopyToClipboard('tag31576');return false;" class="tag-decoration">release-v2.19.2</div></td><td>Releases</td><td><a href="https://github.com/hotio/tautulli/commit/7001ae46b34f0d1866e36e5a327dc2e6ec8fe9e7" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/tautulli/actions/runs/50972635122" target="_blank">2026-12-22 04:30:44</a></td></tr>
<tr><td><div id="tag16473" onclick="CopyToClipboard('tag16473');return false;" class="tag-decoration">testing</div><div id="tag19240" onclick="CopyToClipboard('tag19240');return false;" class="tag-decoration">testing-1bde064</div><div id="tag5549" onclick="CopyToClipboard('tag5549');return false;" class="tag-decoration">testing-2.19.2</div><div id="tag14951" onclick="CopyToClipboard('tag14951');return false;" class="tag-decoration">testing-v2</div><div id="tag2653" onclick="CopyToClipboard('tag2653');return false;" class="tag-decoration">testing-v2.19</div><div id="tag14805" onclick="CopyToClipboard('tag14805');return false;" class="tag-decoration">testing-v2.19.2</div></td><td>Pre-releases</td><td><a href="https://github.com/hotio/tautulli/commit/1bde064162f71558740d0f73230600ed4db8b0d7" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/tautulli/actions/runs/50972643643" target="_blank">2026-12-22 04:30:47</a></td></tr>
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
