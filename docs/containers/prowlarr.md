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
<tr><td><div id="tag23278" onclick="CopyToClipboard('tag23278');return false;" class="tag-decoration">nightly</div><div id="tag13294" onclick="CopyToClipboard('tag13294');return false;" class="tag-decoration">nightly-19c14e0</div><div id="tag14684" onclick="CopyToClipboard('tag14684');return false;" class="tag-decoration">nightly-3.2.0.5844</div></td><td>nightly</td><td><a href="https://github.com/hotio/prowlarr/commit/19c14e080926177a5885c6739d864c2b69515291" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/prowlarr/actions/runs/48050072973" target="_blank">2026-12-08 11:28:19</a></td></tr>
<tr><td><div class="tag-decoration-latest">latest</div><div id="tag5503" onclick="CopyToClipboard('tag5503');return false;" class="tag-decoration">release</div><div id="tag7255" onclick="CopyToClipboard('tag7255');return false;" class="tag-decoration">release-6903c8d</div><div id="tag8067" onclick="CopyToClipboard('tag8067');return false;" class="tag-decoration">release-3.1.0.5799</div></td><td>master</td><td><a href="https://github.com/hotio/prowlarr/commit/6903c8de0163e6535395e727de424022ea233186" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/prowlarr/actions/runs/47568770872" target="_blank">2026-12-05 21:01:25</a></td></tr>
<tr><td><div id="tag14740" onclick="CopyToClipboard('tag14740');return false;" class="tag-decoration">testing</div><div id="tag28783" onclick="CopyToClipboard('tag28783');return false;" class="tag-decoration">testing-fad65da</div><div id="tag23326" onclick="CopyToClipboard('tag23326');return false;" class="tag-decoration">testing-3.2.0.5840</div></td><td>develop</td><td><a href="https://github.com/hotio/prowlarr/commit/fad65daf38e981aa64b79dd47c7218116d295ef7" target="_blank">Modified: meta.json</a></td><td><a href="https://github.com/hotio/prowlarr/actions/runs/47951249134" target="_blank">2026-12-08 00:10:05</a></td></tr>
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
