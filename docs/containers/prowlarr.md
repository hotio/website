---
hide:
  - toc
title: hotio/prowlarr
---

[:octicons-mark-github-16: GitHub](https://github.com/hotio/prowlarr){ class="header-links" target="_blank" rel="noopener" }  
[:octicons-container-16: ghcr.io](https://github.com/orgs/hotio/packages/container/package/prowlarr){ class="header-links" target="_blank" rel="noopener" }  

[:octicons-link-16: Upstream Project](https://github.com/prowlarr/prowlarr){ class="header-links" target="_blank" rel="noopener" }  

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
<tr><td><div id="tag15542" onclick="CopyToClipboard('tag15542');return false;" class="tag-decoration">nightly</div><div id="tag25788" onclick="CopyToClipboard('tag25788');return false;" class="tag-decoration">nightly-14fbbd7</div><div id="tag26486" onclick="CopyToClipboard('tag26486');return false;" class="tag-decoration">nightly-3.2.1.5868</div></td><td>nightly</td><td><a href="https://github.com/hotio/prowlarr/commit/14fbbd78fdc655c1bc0fedfdf02a18477683037e" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/prowlarr/actions/runs/50386254719" target="_blank">2026-12-18 20:53:42</a></td></tr>
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag2815" onclick="CopyToClipboard('tag2815');return false;" class="tag-decoration">release</div><div id="tag13904" onclick="CopyToClipboard('tag13904');return false;" class="tag-decoration">release-b7c5a05</div><div id="tag32460" onclick="CopyToClipboard('tag32460');return false;" class="tag-decoration">release-3.1.0.5799</div></td><td>master</td><td><a href="https://github.com/hotio/prowlarr/commit/b7c5a05308c0d5784fbef960ef2b7a4afdfa0051" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/prowlarr/actions/runs/50386253063" target="_blank">2026-12-18 20:53:42</a></td></tr>
<tr><td><div id="tag10416" onclick="CopyToClipboard('tag10416');return false;" class="tag-decoration">testing</div><div id="tag22849" onclick="CopyToClipboard('tag22849');return false;" class="tag-decoration">testing-c3e5a06</div><div id="tag30163" onclick="CopyToClipboard('tag30163');return false;" class="tag-decoration">testing-3.2.0.5840</div></td><td>develop</td><td><a href="https://github.com/hotio/prowlarr/commit/c3e5a060de90fa59c76e4ce1b074505a78ca7da1" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/prowlarr/actions/runs/50386253746" target="_blank">2026-12-18 20:53:42</a></td></tr>
</tbody>
  </table>
</div>

## Starting the container

=== "cli"

    ```shell linenums="1"
    docker run --rm \
        --name="prowlarr" \
        -p 9696:9696 \
        -e PUID=1000 \
        -e PGID=1000 \
        -e UMASK=002 \
        -e TZ="Etc/UTC" \
        -e WEBUI_PORTS="9696/tcp" \ #(3)!
        -v /<host_folder_config>:/config \
        ghcr.io/hotio/prowlarr
    ```

    --8<-- "includes/annotations.md"

=== "compose"

    ```yaml linenums="1"
    services:
      prowlarr:
        container_name: prowlarr
        image: ghcr.io/hotio/prowlarr
        ports:
          - "9696:9696"
        environment:
          - PUID=1000
          - PGID=1000
          - UMASK=002
          - TZ=Etc/UTC
          - WEBUI_PORTS=9696/tcp #(3)!
        volumes:
          - /<host_folder_config>:/config
    ```

    --8<-- "includes/annotations.md"

--8<-- "includes/wireguard.md"
