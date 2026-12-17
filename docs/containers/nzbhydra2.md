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
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag27140" onclick="CopyToClipboard('tag27140');return false;" class="tag-decoration">release</div><div id="tag11735" onclick="CopyToClipboard('tag11735');return false;" class="tag-decoration">release-15b7610</div><div id="tag30445" onclick="CopyToClipboard('tag30445');return false;" class="tag-decoration">release-9.5.0</div><div id="tag26769" onclick="CopyToClipboard('tag26769');return false;" class="tag-decoration">release-v9</div><div id="tag24332" onclick="CopyToClipboard('tag24332');return false;" class="tag-decoration">release-v9.5</div><div id="tag18257" onclick="CopyToClipboard('tag18257');return false;" class="tag-decoration">release-v9.5.0</div></td><td>Releases</td><td><a href="https://github.com/hotio/nzbhydra2/commit/15b76109f9d7b05782375ebf5854dfd3d6e00260" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/nzbhydra2/actions/runs/50022116945" target="_blank">2026-12-17 09:35:39</a></td></tr>
<tr><td><div id="tag14720" onclick="CopyToClipboard('tag14720');return false;" class="tag-decoration">testing</div><div id="tag8405" onclick="CopyToClipboard('tag8405');return false;" class="tag-decoration">testing-c3fe10b</div><div id="tag20526" onclick="CopyToClipboard('tag20526');return false;" class="tag-decoration">testing-9.5.0</div><div id="tag13882" onclick="CopyToClipboard('tag13882');return false;" class="tag-decoration">testing-v9</div><div id="tag13651" onclick="CopyToClipboard('tag13651');return false;" class="tag-decoration">testing-v9.5</div><div id="tag2277" onclick="CopyToClipboard('tag2277');return false;" class="tag-decoration">testing-v9.5.0</div></td><td>Pre-releases</td><td><a href="https://github.com/hotio/nzbhydra2/commit/c3fe10b5c0b58bbdf5775038701a9802f3b99ecd" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/nzbhydra2/actions/runs/50022112478" target="_blank">2026-12-17 09:35:38</a></td></tr>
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
