---
hide:
  - toc
title: hotio/sabnzbd
---

[:octicons-mark-github-16: GitHub](https://github.com/hotio/sabnzbd){ class="header-links" target="_blank" rel="noopener" }  
[:octicons-container-16: ghcr.io](https://github.com/orgs/hotio/packages/container/package/sabnzbd){ class="header-links" target="_blank" rel="noopener" }  

[:octicons-link-16: Upstream Project](https://github.com/sabnzbd/sabnzbd){ class="header-links" target="_blank" rel="noopener" }  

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
<tr><td><div id="tag12128" onclick="CopyToClipboard('tag12128');return false;" class="tag-decoration">nightly</div><div id="tag31721" onclick="CopyToClipboard('tag31721');return false;" class="tag-decoration">nightly-5c4a913</div><div id="tag3225" onclick="CopyToClipboard('tag3225');return false;" class="tag-decoration">nightly-cd712d95a60f8466a1b848df9b37e6bd64568cbb</div></td><td>Every commit to develop</td><td><a href="https://github.com/hotio/sabnzbd/commit/5c4a913c84cc65074bb841b7c13875dfe3d6f23b" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/sabnzbd/actions/runs/52846792965" target="_blank">2026-12-30 21:48:12</a></td></tr>
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag27522" onclick="CopyToClipboard('tag27522');return false;" class="tag-decoration">release</div><div id="tag5209" onclick="CopyToClipboard('tag5209');return false;" class="tag-decoration">release-5a4a247</div><div id="tag26159" onclick="CopyToClipboard('tag26159');return false;" class="tag-decoration">release-5.2.1</div><div id="tag21681" onclick="CopyToClipboard('tag21681');return false;" class="tag-decoration">release-v5</div><div id="tag19885" onclick="CopyToClipboard('tag19885');return false;" class="tag-decoration">release-v5.2</div><div id="tag14475" onclick="CopyToClipboard('tag14475');return false;" class="tag-decoration">release-v5.2.1</div></td><td>Releases</td><td><a href="https://github.com/hotio/sabnzbd/commit/5a4a247740fb15dccc573a801bd96495b35c787c" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/sabnzbd/actions/runs/52784166205" target="_blank">2026-12-30 15:46:21</a></td></tr>
<tr><td><div id="tag3371" onclick="CopyToClipboard('tag3371');return false;" class="tag-decoration">testing</div><div id="tag17950" onclick="CopyToClipboard('tag17950');return false;" class="tag-decoration">testing-61e4124</div><div id="tag7826" onclick="CopyToClipboard('tag7826');return false;" class="tag-decoration">testing-5.2.1</div><div id="tag27873" onclick="CopyToClipboard('tag27873');return false;" class="tag-decoration">testing-v5</div><div id="tag555" onclick="CopyToClipboard('tag555');return false;" class="tag-decoration">testing-v5.2</div><div id="tag30611" onclick="CopyToClipboard('tag30611');return false;" class="tag-decoration">testing-v5.2.1</div></td><td>Pre-releases</td><td><a href="https://github.com/hotio/sabnzbd/commit/61e412459a49ccdcecaec31296304c6914526dc2" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/sabnzbd/actions/runs/52846792940" target="_blank">2026-12-30 21:48:12</a></td></tr>
</tbody>
  </table>
</div>

## Starting the container

=== "cli"

    ```shell linenums="1"
    docker run --rm \
        --name="sabnzbd" \
        -p 8080:8080 \
        -e PUID=1000 \
        -e PGID=1000 \
        -e UMASK=002 \
        -e WEBUI_PORTS="8080/tcp" \ #(3)!
        -e ARGS="" \
        -e TZ="Etc/UTC" \
        -v /<host_folder_config>:/config \
        -v /<host_folder_data>:/data \
        ghcr.io/hotio/sabnzbd
    ```

    --8<-- "includes/annotations.md"

=== "compose"

    ```yaml linenums="1"
    services:
      sabnzbd:
        container_name: sabnzbd
        image: ghcr.io/hotio/sabnzbd
        ports:
          - "8080:8080"
        environment:
          - PUID=1000
          - PGID=1000
          - UMASK=002
          - TZ=Etc/UTC
          - WEBUI_PORTS=8080/tcp #(3)!
          - ARGS
        volumes:
          - /<host_folder_config>:/config
          - /<host_folder_data>:/data
    ```

    --8<-- "includes/annotations.md"

--8<-- "includes/wireguard.md"
